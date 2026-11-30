# ADR-006: Provider-Specific Queues and Hybrid FIFO Ordering

## Status
**Accepted** (Approved by Project Owner - 2026-11-02)

## Context
In outpatient medical clinics, patient consultations are conducted by specific doctors working in assigned consultation rooms during defined shift hours.
Queue management in this domain requires solving three specific challenges:
1. **Queue Scope:** Should a queue be shared across all doctors in a department (pooled queue) or tied to an individual healthcare provider?
2. **Multi-Service Queues:** How can a single provider handle multiple consultation types (e.g., 15-minute routine follow-up vs. 45-minute new patient consultation) within the same operating session?
3. **Queue Fairness and Operational Realities:** How do we maintain first-in, first-out (FIFO) fairness based on check-in arrival while allowing doctors to temporarily skip an unresponsive patient and recall them with immediate priority when they return, or reinstate an eligible departed patient?

## Decision
We establish provider-scoped queue sessions combined with a hybrid FIFO queue ordering algorithm:

1. **Provider-Specific Sessions:**
   - Every live queue is represented by a `QueueSession` aggregate tied to a single `Provider`, `Location`, and session operating window `[startTime, endTime)`.
   - Providers cannot have overlapping active sessions. This invariant is enforced at the database level using a PostgreSQL `btree_gist` exclusion constraint:
     ```sql
     ALTER TABLE queue_sessions
     ADD CONSTRAINT uq_provider_session_time_exclusion
     EXCLUDE USING gist (
       provider_id WITH =,
       tstzrange(start_time, end_time, '[)') WITH &&
     ) WHERE (status != 'VOIDED');
     ```
   - All sessions except `VOIDED` reserve their provider's time interval. `CLOSED` sessions do not silently release the exclusion window, preventing accidental retroactive overlap; only `VOIDED` releases the reserved interval.
2. **Multi-Service Support via Token Snapshotting:**
   - Rather than scoping the session to a single service, a provider session admits any service that the provider is authorized to perform (via `ProviderService`).
   - When a `QueueToken` is issued, it snapshots the service name (`serviceNameSnapshot` -> `service_name`) and service duration (`serviceDurationMinutesSnapshot` -> `service_duration_minutes`).
   - Wait time estimation for any token in a mixed-service queue is calculated dynamically from per-token duration snapshots:
     $$\text{Estimated Wait} = \text{Remaining Active Estimate} + \sum_{T \in S_{\text{ahead}}} T.\text{serviceDurationMinutesSnapshot}$$
     where tokens ahead ($S_{\text{ahead}}$) follow hybrid FIFO ordering (priority recalled tokens first, then chronological waiting tokens).
     If an active consultation exists:
     - For `IN_SERVICE`, elapsed consultation time starts at `serviceStartedAt`:
       $$\text{Remaining Active Estimate} = \max\left(0, \text{activeToken.serviceDurationMinutesSnapshot} - \lfloor(\text{NOW} - \text{serviceStartedAt}) / 60\text{s}\rfloor\right)$$
       If the consultation exceeds its scheduled duration, the remaining estimate evaluates to 0 minutes, acknowledging that overrunning consultations cannot be predicted with certainty.
     - For `CALLED`, the consultation may not have started yet; elapsed time since `calledAt` is not subtracted as though consultation had begun. The estimate is less certain while a token is `CALLED` (evaluating to the full `serviceDurationMinutesSnapshot`) and may be recalculated when service starts (`IN_SERVICE`).
     Presented as a dynamic estimate, not a guaranteed consultation or appointment time.
3. **Hybrid FIFO Queue Ordering & Token Numbering:**
   - Check-in and walk-in creation allocate sequential integer `QueueToken.tokenNumber` values (`INT NOT NULL`) from a shared `QueueSession.tokenCounter` (`INT NOT NULL DEFAULT 0`) incremented atomically via `UPDATE ... RETURNING` inside the same transaction only after confirming `QueueSession.status === 'OPEN'`, and enforced unique via `(queueSessionId, tokenNumber)`. Aborted/failed transactions roll back uncommitted counter increments atomically; committed numbers are never reused, never use `MAX(tokenNumber) + 1`, and pause/resume does not reset `tokenCounter`. Display tokens are derived at the API/presentation layer (`A-${tokenNumber}` for appointment-linked tokens, `W-${tokenNumber}` for walk-in tokens).
   - The application first locks the `QueueSession` row with `FOR UPDATE`:
     ```sql
     SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR UPDATE;
     ```
   - Checks that the session is `OPEN` and that no active `CALLED` or `IN_SERVICE` token exists.
   - Calling the next patient is driven by a deterministic hybrid ordering query with stable tie-breakers (`created_at ASC, id ASC`) and valid PostgreSQL syntax (`LIMIT 1 FOR UPDATE SKIP LOCKED`):
     ```sql
     SELECT id, token_number, priority_next, recalled_at, queue_order_time
     FROM queue_tokens
     WHERE queue_session_id = :sessionId
       AND status = 'WAITING'
     ORDER BY
       priority_next DESC,
       recalled_at ASC NULLS LAST,
       queue_order_time ASC,
       created_at ASC,
       id ASC
     LIMIT 1
     FOR UPDATE SKIP LOCKED;
     ```
   - `QueueSession FOR UPDATE` serves as the primary call-next serializer. `SKIP LOCKED` skips rows that are locked by other concurrent transactions, preventing lock wait contention or deadlocks if another transaction concurrently holds a lock on a token row. It does not affect ordinary non-locking inspection queries. The partial unique index `single_active_call_per_session` guarantees the single active call invariant at the engine level as defense in depth.
4. **State and Priority Transitions:**
   - **Ordinary Check-in:** Issued with `priority_next = FALSE`, `queue_order_time = NOW()`. Ordered strictly by check-in timestamp.
   - **Start Service & Pause Interaction:** Start Service acquires `QueueSession FOR SHARE` followed by `QueueToken FOR UPDATE`, verifies `OPEN` status (error precedence: `QUEUE_SESSION_CLOSED` -> `QUEUE_SESSION_PAUSED` -> `TOKEN_NOT_CALLED`), and must occur before the 5-minute `CALLED` response window expires (server clock authoritative). Pause (`QueueSession FOR UPDATE`) is rejected with HTTP 409 (`CALLED_TOKEN_PENDING`) if any token is `CALLED`, but is allowed while a token is `IN_SERVICE` (the existing consultation may finish while `PAUSED`).
   - **Skip & Recall:** If a patient does not answer within `CALLED_RESPONSE_WINDOW_MINUTES` (5 min), they are marked `SKIPPED`. One-time priority recall (`recallCount <= 1`) is allowed through `NOW() <= skippedAt + 30 minutes` while the session is `OPEN`. Recalling sets `priority_next = TRUE`, `status = WAITING`, and `recalled_at = NOW()`. Transition to `NO_SHOW_UNRESPONSIVE` is permitted only when `NOW() > skippedAt + 30 minutes`. If the session closes while `NOW() <= skippedAt + 30 minutes`, the token defaults to `UNSERVED_CLINIC_CLOSED`.
   - **Atomic Priority Consumption:** When `callNext` executes, `priority_next` is immediately reset to `FALSE`, ensuring the recalled patient is served next without permanently dominating future queue calls.
   - **Reinstatement at Queue Tail:** If a `PATIENT_DEPARTED` patient returns while the session is `OPEN`, eligible staff (`ORG_ADMIN` in the organization or the assigned `PROVIDER`) may reinstate the token (up to 2 times), updating `queue_order_time` to `NOW()` to place them at the back of the ordinary waiting line while retaining their original check-in timestamp for auditing. `NO_SHOW_UNRESPONSIVE`, `CONSULTATION_ABORTED`, `UNSERVED_CLINIC_CLOSED`, and `ACCIDENTAL_CANCELLATION` are ineligible in Phase 1.

## Alternatives Considered
- **Centralized Pooled Queues:** A single queue where patients are called by the next available provider. Rejected for Phase 1 because outpatient healthcare typically requires patient-doctor continuity; pooled queues will be considered as an optional future enhancement for urgent care scenarios.
- **Strict Timestamp-Only FIFO:** Rejected because it makes skipping impossible: if an unresponsive patient remains at the head of the queue, the entire clinic stops. If moved back without recall priority, a patient who stepped out to use the restroom would be forced to wait behind 20 new arrivals.

## Consequences
### Positive
- Matches real-world outpatient clinical workflows where doctors manage their own patient lists.
- Deterministic `callNext` execution using `QueueSession FOR UPDATE` and `FOR UPDATE SKIP LOCKED` without lock wait contention.
- Resilient queue operation: no single absent patient can block the clinic.
- Accurate wait time estimates reflecting varying consultation lengths.

### Liabilities
- Load imbalance across providers cannot be automatically rebalanced by the system in Phase 1; staff must manually rebook or reassign patients if one doctor falls behind.

