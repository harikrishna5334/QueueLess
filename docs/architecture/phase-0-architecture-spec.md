# Phase 0 Architecture Specification - QueueLess

**Status:** Approved by Project Owner (Phase 0 Complete).

---

## 1. Goals and Non-Goals

### Goals
- Design a portfolio-grade full-stack appointment and live-queue management platform.
- Demonstrate deep backend Node.js engineering, TypeScript, PostgreSQL relational modeling, concurrency control, and clean architecture.
- Establish robust domain invariants at both application logic and PostgreSQL constraint levels.
- Design a clean modular monolith in Phase 1 that prepares for event-driven architecture (Kafka/CDC) and cloud deployment in later phases.
- Build a responsive, accessible React frontend from Day 1 to provide a demonstrable product layer.

### Non-Goals (Strict Phase & Project Boundaries)
- **Clinical Records**: Not a medical record or Electronic Health Record (EHR) system. No diagnoses, prescriptions, lab results, or clinical documentation.
- **Payments & Billing**: Permanently out of scope. No payments, invoicing, subscriptions, or monetization.
- **SMS Gateways**: Not implemented due to per-message carrier costs and lack of durable free tiers.
- **Microservices from Day 1**: No microservices, service meshes, or distributed transactions in Phase 1.
- **Premature Infrastructure**: No Redis, WebSockets, Kafka, Docker, Kubernetes, or cloud resources in Phase 1.

---

## 2. System Context and Actors

| Actor | Access Mode | Primary Responsibilities |
| :--- | :--- | :--- |
| **Patient (Authenticated)** | JWT Session | Registers universally; books and reschedules appointments across clinics; checks in within `[Start - 15 min, Start + 15 min]`; tracks queue position via `GET /api/v1/queue-tokens/:tokenId/tracking`. |
| **Guest Walk-In (Unauthenticated)** | Header Auth (`X-Queue-Tracking-Token`) | Joins open live queue at clinic kiosk/desk (`POST /api/v1/queue-sessions/:sessionId/walk-ins`); receives token number and 256-bit CSPRNG tracking secret; tracks queue position via PII-free `GET /api/v1/public/queue-tracking`. |
| **Provider (Clinician)** | Scoped Staff (`PROVIDER`) | Assigned to a single location; manages daily shift queue (open/pause/resume/close); calls next patient; starts consultations (`< 5 min`); skips absent patients; recalls eligible patients; completes or aborts consultations; executes eligible reinstatements (`PATIENT_DEPARTED`). |
| **Organization Administrator** | Scoped Staff (`ORG_ADMIN`) | Configures locations, services, provider profiles (new or existing `User` accounts), and weekly/exception availability; schedules/voids queue shifts; deactivates providers with row locking; views org-scoped audit history (`GET /api/v1/organizations/:organizationId/audit-events`); executes eligible reinstatements (`PATIENT_DEPARTED`). |

---

## 3. Container / Component Architecture (Modular Monolith)

Phase 1 operates as a single deployable modular monolith:

```
+------------------------------------------------------------------------+
|                        QueueLess Web (apps/web)                        |
|   React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query     |
+-----------------------------------+------------------------------------+
                                    | HTTP / REST (/api/v1/)
                                    v
+------------------------------------------------------------------------+
|                        QueueLess API (apps/api)                        |
|   Node.js, Express, TypeScript, Zod Schema Validation, Winston/Pino    |
|                                                                        |
|   +----------------------------------------------------------------+   |
|   | Modules: Auth, Users, Orgs, Locations, Providers, Services,    |   |
|   |          Appointments, Queue, AuditLog                         |   |
|   +-------------------------------+--------------------------------+   |
|                                   |                                    |
|   +-------------------------------v--------------------------------+   |
|   | Persistence Layer: Repositories & Prisma ORM Client            |   |
|   +-------------------------------+--------------------------------+   |
+-----------------------------------+------------------------------------+
                                    | SQL (TCP 5432)
                                    v
+------------------------------------------------------------------------+
|                  PostgreSQL Database Engine (v16+)                     |
|   - Relational Tables & B-Tree Indexes                                 |
|   - PostgreSQL btree_gist Extension & Range Exclusion Constraints      |
|   - Partial Unique Indexes (single active call per session)            |
|   - Composite Foreign Keys & Restrictive Cascades                      |
|   - Immutable Append-Only Audit Trigger (trg_audit_events_immutable)   |
+------------------------------------------------------------------------+
```

---

## 4. Monorepo and Module Boundaries

### Monorepo Layout (`pnpm` Workspaces)
```
queueless/
|-- apps/
|   |-- web/          # React SPA
|   \-- api/          # Express Modular Monolith API
|-- packages/
|   |-- shared/       # Shared types, Zod schemas, error codes, constants
|   \-- config/       # Shared TypeScript, ESLint, Prettier configs
|-- infrastructure/   # Docker, Terraform, Kubernetes (Phase-gated)
\-- docs/             # Canonical project architecture, domain specs, ADRs
```

### Backend Internal Architecture (`apps/api/src/`)
```
src/
|-- config/           # Environment variables, startup validation
|-- middleware/       # Auth JWT, error handler, rate limiters, tracking header
|-- modules/          # Vertical domain slices (Controller -> Service -> Repository)
|   |-- auth/
|   |-- users/
|   |-- organizations/
|   |-- locations/
|   |-- providers/
|   |-- services/
|   |-- appointments/
|   |-- queue/
|   \-- audit/
|-- database/         # Prisma schema, custom raw migrations, seed data
|-- shared/           # Error classes, logger, types, utils
|-- app.ts            # Express application configuration
\-- server.ts         # HTTP server entrypoint
```
**Request Flow Rule**:
`Route -> Middleware -> Controller (thin) -> Service (domain rules) -> Repository -> Prisma/PostgreSQL`.

---

## 5. Domain Model and Relational Integrity

Refer to [docs/domain/domain-model.md](../domain/domain-model.md) for full entity field listings and Mermaid ERD.

### Key Database Integrity Constraints
1. **Provider Assignment & Membership Integrity**: `Provider.locationId` binds each clinician to one `Location` (`ON DELETE RESTRICT`). `Provider` also carries fixed discriminator `role = 'PROVIDER'` (`CHECK (role = 'PROVIDER')`) with composite foreign key referencing `OrganizationMembership(userId, organizationId, role) ON DELETE RESTRICT`.
2. **Appointment Overlap Prevention**:
   - `uq_appointments_provider_time_exclusion`: PostgreSQL `btree_gist` exclusion constraint on `(provider_id WITH =, tstzrange(scheduled_start_time, scheduled_end_time, '[)') WITH &&) WHERE (status IN ('BOOKED', 'CHECKED_IN'))`.
   - `uq_appointments_patient_time_exclusion`: PostgreSQL `btree_gist` exclusion constraint on `(patient_id WITH =, tstzrange(scheduled_start_time, scheduled_end_time, '[)') WITH &&) WHERE (status IN ('BOOKED', 'CHECKED_IN'))`.
3. **Provider Shift Overlap Prevention**: `uq_provider_session_time_exclusion` on `QueueSession`: PostgreSQL `btree_gist` exclusion on `(provider_id WITH =, tstzrange(start_time, end_time, '[)') WITH &&) WHERE (status != 'VOIDED')`.
4. **Session Timing Validity**: `CHECK (start_time < end_time)`.
5. **Availability & Date Exceptions**: `ProviderAvailability` enforces mandatory `effectiveStartDate` and nullable `effectiveEndDate` with non-overlapping effective ranges; `ProviderAvailabilityException` and `ProviderAvailabilityExceptionInterval` capture date-level overrides (`reason` nullable and staff-only).
6. **Single Active Call Invariant**: `CREATE UNIQUE INDEX single_active_call_per_session ON queue_tokens(queue_session_id) WHERE status IN ('CALLED', 'IN_SERVICE')`.
7. **Token Multiplicity & Sequential Numbering**: `@unique(map: "uq_queue_tokens_appointment_id")` on `QueueToken.appointmentId`, plus `@@unique([queueSessionId, tokenNumber])` for integer sequence `tokenNumber` allocated via `QueueSession.tokenCounter` (`A-${tokenNumber}` / `W-${tokenNumber}` derived for display).
8. **Immutable Audit Ledger**: `trg_audit_events_immutable` PostgreSQL trigger blocking any `UPDATE` or `DELETE` on `audit_events` via SQLSTATE `P0001` (`raise_exception`), paired with `ON DELETE RESTRICT` on both `organization_id` and `actor_user_id`. Triggers protect against application logic bugs, but do not prevent alterations by database superusers or database owners.

---

## 6. Appointment Lifecycle

### State Machine
`BOOKED -> CHECKED_IN -> CANCELLED | NO_SHOW | COMPLETED` *(with `COMPLETED` and Session Closure linked Appointment synchronization explicitly open pending owner approval)*, plus `BOOKED -> BOOKED` *(Reschedule)* and `CANCELLED -> CHECKED_IN` *(Reinstatement)*.

### Rules
- **Booking & Duration Snapshot**: Appointments capture `serviceDurationMinutesSnapshot` at booking time and verify active provider status plus effective weekly/exception availability.
- **Rescheduling**: While `BOOKED`, `POST /api/v1/appointments/:appointmentId/reschedule` permits patient owner or `ORG_ADMIN` to reschedule in place for the **same provider and same service only** (non-overlapping constraints still enforced).
- **Advance Cancellation**: Patient or `ORG_ADMIN` cancels before check-in (`BOOKED -> CANCELLED`). Slot is freed; no token exists.
- **Check-In Window**: Patient or authorized staff checks in within the inclusive window `scheduledStartTime - 15 minutes <= NOW() <= scheduledStartTime + 15 minutes` (`APPOINTMENT_CHECKIN_GRACE_MINUTES = 15`). Transitions `BOOKED -> CHECKED_IN` and transactionally creates `QueueToken` in `WAITING` (`serviceNameSnapshot` and `serviceDurationMinutesSnapshot` copied). The check-in window does not extend to `scheduledEndTime`.
- **Pre-Check-In Forfeit**: Strictly after the upper check-in boundary (`NOW() > scheduledStartTime + 15 minutes`), an unchecked-in `BOOKED` appointment may transition `BOOKED -> NO_SHOW` (`POST /api/v1/appointments/:appointmentId/no-show`) with optional nullable `noShowReason` (distinct from QueueToken response/return no-show semantics).
- **Aborted Consultation**: If a consultation is aborted mid-service (`POST /api/v1/queue-tokens/:tokenId/abort-consultation`), linked appointment transitions `CHECKED_IN -> CANCELLED` with reason `CONSULTATION_ABORTED`.
- **Open Appointment Synchronization Items (Pending Owner Approval)**:
  1. **Token `COMPLETED` Sync**: Exact `Appointment` synchronization behavior when a linked `QueueToken` completes (`IN_SERVICE -> COMPLETED`) remains explicitly open pending owner approval.
  2. **Session Closure Sync**: Exact `Appointment` synchronization behavior when `QueueSession` closure resolves a linked token to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE` remains explicitly open pending owner approval.

---

## 7. QueueSession and QueueToken Lifecycle

### QueueSession Lifecycle
- `SCHEDULED -> OPEN <-> PAUSED -> CLOSED`
- `SCHEDULED -> VOIDED`

- **`SCHEDULED`**: Shift planned on calendar (`overrideReason` required when scheduling outside effective recurring availability and applicable date exceptions; not required when within valid availability). Zero tokens exist (`tokenCounter = 0`).
- **`OPEN`**: Shift active. Sets `openedAt = NOW()` on first transition to `OPEN`. Check-ins, walk-ins, and patient calls permitted.
- **`PAUSED`**: Calling, check-ins, and walk-ins suspended; existing tokens preserved (`Resume` preserves original `openedAt`). Per DR-12, `Pause` (`OPEN -> PAUSED`) is permitted while a token is `IN_SERVICE` (ongoing consultations may finish while `PAUSED`) and is rejected with `409 Conflict` (`CALLED_TOKEN_PENDING`) **only** when a token is `CALLED`.
- **`CLOSED`**: Shift ended (`closedAt = NOW()`). Unresolved `QueueToken` rows deterministically resolved. Blocked (`409 Conflict`, `ACTIVE_CONSULTATION_IN_PROGRESS`) if any token is `IN_SERVICE`.
- **`VOIDED`**: Accidental session eliminated before opening. Permitted strictly for `ORG_ADMIN`, strictly while `SCHEDULED`, and strictly when `tokenCounter === 0`.

### QueueToken Lifecycle
- `WAITING -> CALLED -> IN_SERVICE -> COMPLETED`
- `CALLED -> SKIPPED -> WAITING (Recall)`
- `CALLED / SKIPPED / WAITING -> CANCELLED`
- `CANCELLED -> WAITING (Reinstatement)`

- **`CALLED` Response Window**: 5 minutes (`CALLED_RESPONSE_WINDOW_MINUTES = 5`). `Start Service` is permitted only while `NOW() < calledAt + 5 minutes` (`CALLED_RESPONSE_WINDOW_EXPIRED` otherwise). Provider must wait the full 5 minutes (`NOW() >= calledAt + 5 minutes`) before skipping (`CALLED -> SKIPPED`).
- **`SKIPPED` Return Window**: 30 minutes (`SKIPPED_RETURN_WINDOW_MINUTES = 30`). One-time priority recall (`recallCount < 1`) by `ORG_ADMIN` or assigned `PROVIDER` is allowed through `NOW() <= skippedAt + 30 minutes` while the session is `OPEN`. Transition to `CANCELLED` (`NO_SHOW_UNRESPONSIVE`, via `POST /api/v1/queue-tokens/:tokenId/no-show`) is allowed only when `NOW() > skippedAt + 30 minutes` while `OPEN` (or on closure when expired). If the session closes while `NOW() <= skippedAt + 30 minutes`, the token defaults to `UNSERVED_CLINIC_CLOSED`.
- **`WAITING` Protection**: Waiting tokens can never be marked no-show (`NO_SHOW_UNRESPONSIVE` is strictly forbidden).
- **Reinstatement Rules**: Permitted at most twice (`reinstatementCount < 2`) by `ORG_ADMIN` or assigned `PROVIDER` strictly for `PATIENT_DEPARTED` while the same `QueueSession` is `OPEN` (`ACCIDENTAL_CANCELLATION` is removed and invalid). Reinstated tokens rejoin at the tail of the ordinary queue (`queue_order_time = NOW()`). `NO_SHOW_UNRESPONSIVE`, `CONSULTATION_ABORTED`, and `UNSERVED_CLINIC_CLOSED` are permanently ineligible.

---

## 8. Authentication and Authorization

### User & Identity Model
- Universal `User` identity: all registered users possess patient access globally without tenant boundaries.
- Organization-scoped authorization: `OrganizationMembership` grants `ORG_ADMIN` or `PROVIDER` roles for a specific clinic.
- Dual memberships permitted: a user may hold both `ORG_ADMIN` and `PROVIDER` in the same organization.
- Provider onboarding (`POST /api/v1/organizations/:id/providers`) supports creating a new `User` or linking an existing verified `User` by email, anchored to an active `PROVIDER` membership and one `Location`.

### Token Strategy & Security Controls (ADR-004 Accepted - Option 1 Selected)
- **Access Tokens**: Short-lived JWT (15-minute expiration) containing `userId`, `email`, and active membership roles. Held strictly in client JavaScript memory (`never` persisted in `localStorage` or `sessionStorage`) and sent via `Authorization: Bearer <jwt_access_token>`. Multi-tab state synchronizes via `BroadcastChannel` and Web Locks (`navigator.locks`).
- **Refresh Tokens**: 7-day database-backed single-use rotating tokens in `HttpOnly`, `SameSite=Lax`, `Path=/api/v1/auth` cookies (`Secure` required when non-local/production).
- **CSRF & Origin Protection**: Cookie-authenticated endpoints (`POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`) validate server-side `Origin`/`Referer` allowlist and synchronizer `X-CSRF-Token` against stored `csrfTokenHash` (`POST /api/v1/auth/csrf/bootstrap` initializes fresh browser sessions). Invalid CSRF returns `403` without revoking refresh families.
- **Rotation, Reuse Detection & Reset Revocation**: `/refresh` acquires `RefreshToken FOR UPDATE`, validates state, performs atomic rotation (`usedAt`, `replacedByTokenId`), and revokes the full `familyId` on reuse detection (`401`). `POST /api/v1/auth/logout` operates via cookie + CSRF even without an active access JWT. `PasswordResetToken` expires in 15 minutes, invalidates prior unconsumed reset tokens on issuance, and revokes all active refresh-token families upon reset consumption.
- **Rate Limiting**: Phase 1 enforces baseline rate limits (`429 Too Many Requests`, `RATE_LIMIT_EXCEEDED`) across `login`, `register`, `refresh`, `forgot-password`, `reset-password`, guest tracking, and public read endpoints.

---

## 9. API Conventions & Error Mapping

- Base path `/api/v1/`. Consistent JSON error envelope `{ "error": { "code", "message" } }` (not RFC 7807 `ProblemDetails`).
- Unwrapped PostgreSQL / Prisma driver adapter (`pg` / `driverAdapterError`) SQLSTATE mapping:
  - `23505`: Unique constraint violation (`uq_queue_tokens_appointment_id` -> `APPOINTMENT_ALREADY_HAS_QUEUE_TOKEN`, `single_active_call_per_session` -> `ACTIVE_CALL_IN_PROGRESS`, `users_email_key` -> `EMAIL_ALREADY_REGISTERED`).
  - `23P01`: Range exclusion violation (`uq_appointments_provider_time_exclusion` -> `PROVIDER_APPOINTMENT_OVERLAP`, `uq_appointments_patient_time_exclusion` -> `PATIENT_APPOINTMENT_OVERLAP`, `uq_provider_session_time_exclusion` -> `PROVIDER_QUEUE_SESSION_OVERLAP`).
  - `23503`: Foreign key violation (`fk_provider_membership` -> `INVALID_PROVIDER_MEMBERSHIP`).
  - `23514`: Check constraint violation (`INVALID_SESSION_TIMES`, `INVALID_TOKEN_IDENTITY`).
  - `P0001` (with message contract): PostgreSQL trigger exception (`trg_audit_events_immutable`, matching `'Audit records are immutable'` -> `AUDIT_LOG_IMMUTABLE`). Unmatched `P0001` maps to `INTERNAL_SERVER_ERROR`.
- Detailed conventions and full endpoint catalog are documented in [docs/api/api-conventions.md](../api/api-conventions.md).

---

## 10. Consistency, Concurrency, and Locking Architecture

### 10.1 Global Lock Acquisition Hierarchy
All multi-table transactions must acquire row locks in this exact hierarchy:
`Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken`
Whenever multiple rows of the same entity are locked within a transaction, they must be acquired in deterministic primary-key order (`ORDER BY id ASC`).

### 10.2 Provider Coordination Locking
- **Deactivation**: Acquires exclusive row lock `SELECT id, is_active FROM providers WHERE id = $id FOR UPDATE`. Rejects deactivation if any `SCHEDULED`, `OPEN`, or `PAUSED` `QueueSession` exists, or if any unresolved `CHECKED_IN` appointment (even with no `QueueSession` or past `scheduledEndTime`), future `BOOKED` appointment, or `BOOKED` appointment within its inclusive check-in window (including 15-minute grace) exists. Does not silently cancel, reassign, or move appointments; existing appointments must be resolved via authorized workflows first. Deactivates provider and membership atomically; logs audit event.
- **Availability / Exception Mutation (`DR-08`)**: Acquires exclusive row lock `SELECT id, is_active FROM providers WHERE id = $id FOR UPDATE` before checking active `BOOKED` and `CHECKED_IN` appointments and updating `ProviderAvailability` or `ProviderAvailabilityException` (`type = FULL_DAY_CLOSED | CUSTOM_HOURS`). Rejects conflicting mutations with `409 Conflict` so affected appointments are resolved via authorized cancellation or rescheduling first; never silently cancels, moves, reassigns, or invalidates appointments, and never silently modifies existing `QueueSession` records.
- **Booking, Rescheduling & Session Creation**: Acquires shared lock `SELECT id, is_active FROM providers WHERE id = $id FOR SHARE`. Waits if deactivation or schedule mutation is in-flight; aborts with `PROVIDER_INACTIVE` if `is_active === false`.

### 10.3 QueueSession Check-In, Walk-In & Call-Next Serialization
- **Check-In & Walk-In Token Allocation**: Both operations acquire `SELECT id, status, token_counter FROM queue_sessions WHERE id = :sessionId FOR UPDATE` first (and check-in then locks `Appointment FOR UPDATE` to strictly obey `QueueSession -> Appointment`), verify `status === 'OPEN'`, atomically increment `token_counter` via `UPDATE ... RETURNING`, persist integer `QueueToken.tokenNumber`, and derive display values at the API/presentation layer (`A-${tokenNumber}` for appointments, `W-${tokenNumber}` for walk-ins). Aborted transactions roll back uncommitted increments atomically; committed numbers are never reused.
- **Call Next Serialization**:
  1. Acquires `SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR UPDATE`.
  2. Verifies `QueueSession.status === 'OPEN'` and zero tokens with `status IN ('CALLED', 'IN_SERVICE')`.
  3. Selects next eligible candidate and locks it:
     ```sql
     SELECT id, token_number, priority_next, recalled_at, queue_order_time, created_at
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
  4. Consumes recall priority (`priority_next = FALSE`), transitions token to `CALLED`, sets `called_at = NOW()`, and records `TOKEN_CALLED` in `audit_events`. Backstopped by `single_active_call_per_session`.

### 10.4 Start Service, Pause, Reinstatement, and Session-Closure Protocols
1. **Locking Order**: Strictly respects `QueueSession -> Appointment -> QueueToken`.
2. **Start Service Protocol (`QueueSession FOR SHARE -> QueueToken FOR UPDATE`)**:
   - Invoked by the assigned `PROVIDER` (`POST /api/v1/queue-tokens/:tokenId/start-service`).
   - First acquires `SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR SHARE`, then acquires `SELECT id, status, called_at FROM queue_tokens WHERE id = :tokenId FOR UPDATE`.
   - Enforces post-lock guard precedence: rejects if `QueueSession.status !== 'OPEN'` (`QUEUE_SESSION_CLOSED` or `QUEUE_SESSION_PAUSED`), rejects if `token.status !== 'CALLED'` (`TOKEN_NOT_CALLED`), and rejects if `NOW() >= calledAt + INTERVAL '5 minutes'` (`CALLED_RESPONSE_WINDOW_EXPIRED`).
   - **Race Handling with Pause & Close**: Both `Pause` and `Session Closure` acquire `QueueSession FOR UPDATE`, while `Start Service` holds `QueueSession FOR SHARE`:
     - If `Start Service` acquires `QueueSession FOR SHARE` first and transitions the `CALLED` token to `IN_SERVICE`, a waiting `Pause` succeeds (`OPEN -> PAUSED`, allowing the ongoing consultation to finish while `PAUSED`), whereas a waiting `Close` aborts (`409 Conflict`, `ACTIVE_CONSULTATION_IN_PROGRESS`).
     - If `Pause` or `Close` acquires `QueueSession FOR UPDATE` first, a waiting `Start Service` subsequently rejects because the session is `PAUSED` (`QUEUE_SESSION_PAUSED`) or `CLOSED` (`QUEUE_SESSION_CLOSED`).
3. **Pause & Resume Protocol (DR-12)**:
   - Acquires `QueueSession FOR UPDATE`. `Pause` is permitted while a token is `IN_SERVICE` (ongoing consultations may finish while the session remains `PAUSED`) and rejects with `409 Conflict` (`CALLED_TOKEN_PENDING`) **only** if any token is `CALLED`. `Resume` transitions `PAUSED -> OPEN` without modifying `openedAt`.
4. **Reinstatement Protocol (`ORG_ADMIN` or Assigned `PROVIDER`)**:
   - Acquires `QueueSession FOR UPDATE`, verifies `status === 'OPEN'`, locks linked `Appointment FOR UPDATE` (if linked), then locks `QueueToken FOR UPDATE`.
   - Validates `status === 'CANCELLED'`, **`cancellationReason === 'PATIENT_DEPARTED'` only**, and `reinstatementCount < 2`.
   - Restores token to `WAITING` at queue tail (`queue_order_time = NOW()`), increments `reinstatementCount`, synchronizes linked appointment to `CHECKED_IN`, issues fresh guest tracking secret if guest walk-in, and records `TOKEN_REINSTATED`.
5. **Session Closure Protocol (`ORG_ADMIN` or Assigned `PROVIDER`)**:
   - Acquires `QueueSession FOR UPDATE`, verifies `OPEN` or `PAUSED` and zero `IN_SERVICE` tokens (`409`, `ACTIVE_CONSULTATION_IN_PROGRESS`).
   - Identifies unresolved tokens (`WAITING`, `CALLED`, `SKIPPED`), locks distinct linked `Appointment` rows (`ORDER BY id ASC FOR UPDATE`), locks affected `QueueToken` rows (`ORDER BY id ASC FOR UPDATE`), re-verifies zero `IN_SERVICE` tokens, deterministically resolves all `QueueToken` rows (`WAITING` -> `UNSERVED_CLINIC_CLOSED`; `CALLED` -> `NO_SHOW_UNRESPONSIVE` if `>= 5m` else `UNSERVED_CLINIC_CLOSED`; `SKIPPED` -> `NO_SHOW_UNRESPONSIVE` if `> 30m` else `UNSERVED_CLINIC_CLOSED`), sets `status = 'CLOSED'` and `closedAt = NOW()`, and commits atomically.
   - **[OPEN DESIGN ITEM - Pending Owner Approval]**: Exact linked `Appointment` status synchronization when session closure resolves tokens to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE`.

### 10.5 Multi-Table Transaction Isolation & Locking Matrix
Transactions default to `READ COMMITTED` paired with explicit row-level locks (`FOR UPDATE` / `FOR SHARE`) and PostgreSQL exclusion/unique constraints rather than blanket `Serializable` isolation. Global lock order: `Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken` (`ORDER BY id ASC` within an entity).

| Operation | Isolation | Permitted `QueueSession` States | `QueueSession` Lock? | Lock Acquisition Sequence | Concurrency, Post-Lock Revalidation & Safety Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Appointment Booking / Rescheduling** | `READ COMMITTED` | N/A | No | `Provider FOR SHARE` (-> `Appointment FOR UPDATE` on reschedule) | Verifies `is_active = TRUE` + schedule; relies on `uq_appointments_provider_time_exclusion` & `uq_appointments_patient_time_exclusion`. |
| **Availability / Exception Mutation** | `READ COMMITTED` | Any (never silently altered) | No | `Provider FOR UPDATE` -> target schedule rows `FOR UPDATE` | Checks active `BOOKED` & `CHECKED_IN` appointments against proposed schedule; rejects conflicts with `409 Conflict` without silently altering appointments or `QueueSession` records. |
| **Provider Deactivation** | `READ COMMITTED` | Blocks `SCHEDULED`/`OPEN`/`PAUSED` | No | `Provider FOR UPDATE` | Blocks concurrent booking/session creation; rejects on active sessions, unresolved `CHECKED_IN`, future `BOOKED`, or `BOOKED` within check-in grace window. |
| **Check-In / Walk-In** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` (-> `Appointment FOR UPDATE`) | Revalidates `OPEN` under lock; increments `tokenCounter` for integer `tokenNumber` (`A-${tokenNumber}`/`W-${tokenNumber}` display); `uq_queue_tokens_appointment_id` prevents duplicate check-in. |
| **Call Next** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `QueueToken FOR UPDATE SKIP LOCKED` | Serialized against `Pause`/`Close`; revalidates `OPEN`; `created_at ASC, id ASC` tie-breaker + `single_active_call_per_session`. |
| **Start Service** | `READ COMMITTED` | `OPEN` only | Yes (`FOR SHARE`) | `QueueSession FOR SHARE` -> `QueueToken FOR UPDATE` | Blocks against `Pause`/`Close`; revalidates `OPEN`, `CALLED`, and `NOW() < calledAt + 5m`. |
| **Pause / Resume Session** | `READ COMMITTED` | `OPEN` (`Pause`), `PAUSED` (`Resume`) | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` | `Pause` checks zero `CALLED` (`CALLED_TOKEN_PENDING`); allowed while `IN_SERVICE` (ongoing consultation finishes while `PAUSED`). |
| **Skip Patient** | `READ COMMITTED` | `OPEN` only | No | `QueueToken FOR UPDATE` | Safe without session lock: `Pause` is barred by `CALLED_TOKEN_PENDING`, and `Session Closure` locks unresolved `QueueToken` rows `FOR UPDATE`. Revalidates `token.status === 'CALLED'`, `NOW() >= calledAt + 5m`, and `QueueSession.status === 'OPEN'` after lock (if Closure committed first, token is `CANCELLED` and Skip aborts). |
| **QueueToken No-Show (`SKIPPED`)** | `READ COMMITTED` | `OPEN` only | Yes (`FOR SHARE`, held until commit) | `QueueSession FOR SHARE -> Appointment FOR UPDATE` (if linked) `-> QueueToken FOR UPDATE` | Holding `QueueSession FOR SHARE` until commit prevents concurrent `Pause` or `Session Closure` (`QueueSession FOR UPDATE`) from changing the session state mid-transaction while preserving appointment-before-token order. Revalidates `QueueSession.status === 'OPEN'`, `token.status === 'SKIPPED'`, and `NOW() > skippedAt + 30m` after acquiring the locks. |
| **Complete Service** | `READ COMMITTED` | `OPEN` or `PAUSED` | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Safe without session lock: `Session Closure` blocks whenever `IN_SERVICE` exists (`409`), and DR-12 `Pause` permits `IN_SERVICE` consultations to finish. Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')` after locking. |
| **Abort Consultation** | `READ COMMITTED` | `OPEN` or `PAUSED` | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Safe without session lock for the same reason (`Closure` blocks on `IN_SERVICE`; `Pause` allows `IN_SERVICE` finish). Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')`, synchronizing `Appointment -> CANCELLED` (`CONSULTATION_ABORTED`). |
| **Patient Departure / Token Cancellation** | `READ COMMITTED` | `OPEN` or `PAUSED` (`WAITING`/`SKIPPED`); `OPEN` (`CALLED`) | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Matching `Appointment -> QueueToken` lock order prevents deadlock vs Closure. Safe without session lock: Closure cannot set `CLOSED` without locking the token `FOR UPDATE`. Revalidates `token.status IN ('WAITING', 'CALLED', 'SKIPPED')` and `QueueSession.status IN ('OPEN', 'PAUSED')` under lock. |
| **Recall Patient** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `QueueToken FOR UPDATE` | Serialized against `Pause`/`Close`; revalidates `QueueSession.status === 'OPEN'`, `token.status === 'SKIPPED'`, `recallCount < 1`, and `NOW() <= skippedAt + 30m`. |
| **Reinstatement** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `Appointment FOR UPDATE` -> `QueueToken FOR UPDATE` | Serialized against `Pause`/`Close`; revalidates `QueueSession.status === 'OPEN'`, `token.status === 'CANCELLED'`, `PATIENT_DEPARTED` only, `reinstatementCount < 2`. |
| **Session Closure** | `READ COMMITTED` | `OPEN` or `PAUSED` | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `Appointment FOR UPDATE` -> `QueueToken FOR UPDATE` | Blocks `Start Service` (`FOR SHARE`) and `Pause` (`FOR UPDATE`); pre- and post-lock revalidation aborts with `409` (`ACTIVE_CONSULTATION_IN_PROGRESS`) if any `IN_SERVICE` token exists; resolves unresolved tokens and sets `closedAt = NOW()`. |
| **Refresh Token Rotation** | `READ COMMITTED` | N/A | No | `RefreshToken FOR UPDATE` | Atomic rotation (`usedAt`, `replacedByTokenId`) + reuse family revocation after CSRF verification. |

**Deadlock Avoidance**: The analyzed queue and booking paths follow the documented lock acquisition order and deterministic primary-key ordering (`ORDER BY id ASC`), subject to the stated transaction assumptions. This is not a proof of application-wide deadlock freedom.

### 10.6 Dynamic Wait-Time Estimation Architecture
Wait time is calculated dynamically per-token using each token's snapshot service duration (`serviceDurationMinutesSnapshot`), providing accurate estimates for mixed-service queues (e.g., General Consultation = 30 min, Follow-up = 15 min, Specialist = 45 min):

$$\text{Estimated Wait (Minutes)} = \text{Remaining Active Estimate} + \sum_{T \in S_{\text{ahead}}} T.\text{serviceDurationMinutesSnapshot}$$

1. **Tokens Ahead ($S_{\text{ahead}}$)**:
   All `WAITING` tokens in the same `QueueSession` that precede the target token under the hybrid FIFO ordering:
   - Priority recalled tokens (`priorityNext = TRUE`) ordered by `recalledAt ASC NULLS LAST`.
   - Ordinary waiting tokens (`priorityNext = FALSE`) ordered by `queueOrderTime ASC, createdAt ASC, id ASC`.
2. **Active Consultation Approximation & Known Limitations**:
   If a token in the session is currently active:
   - **`IN_SERVICE`**: Elapsed consultation time starts at `serviceStartedAt`. Let $\text{elapsedMinutes} = \lfloor(\text{NOW} - \text{serviceStartedAt}) / 60\text{s}\rfloor$. The remaining active estimate is:
     $$\text{Remaining Active Estimate} = \max\left(0, \text{activeToken.serviceDurationMinutesSnapshot} - \text{elapsedMinutes}\right)$$
     If the consultation overruns scheduled duration ($\text{elapsedMinutes} > \text{serviceDurationMinutesSnapshot}$), the remaining estimate clamps to 0 minutes, acknowledging that overrunning consultations cannot be predicted with certainty without clinical telemetry.
   - **`CALLED`**: The consultation may not have started yet (patient is responding to the call or walking into the consultation room). Elapsed time since `calledAt` is NOT subtracted as though consultation had begun. Instead, $\text{Remaining Active Estimate} = \text{activeToken.serviceDurationMinutesSnapshot}$. The estimate is less certain while a token is `CALLED` and may be recalculated when service starts (`IN_SERVICE`).
   - If no token is `CALLED` or `IN_SERVICE`, $\text{Remaining Active Estimate} = 0$.
3. **Operational Presentation**:
   - The result is explicitly presented as a dynamic **estimate**, never as a guaranteed consultation or appointment time.

### 10.7 Bounded Concurrency Retry Wrapper
Interactive transactions default to PostgreSQL `READ COMMITTED` (since explicit row locking and GiST/unique constraints protect invariants) and may accept an optional explicit isolation level where justified, wrapped with bounded exponential backoff retries (up to 4 total attempts: 1 initial + 3 retries) for transient serialization or deadlock errors (`40001`, `40P01`, and Prisma `P2034`):
```typescript
async function runWithRetry<T>(
  operation: (tx: Prisma.TransactionClient) => Promise<T>,
  options: { maxRetries?: number; initialDelayMs?: number; isolationLevel?: Prisma.TransactionIsolationLevel } = {}
): Promise<T> {
  const { maxRetries = 3, initialDelayMs = 50, isolationLevel = 'ReadCommitted' } = options;
  let attempt = 0;
  while (true) {
    try {
      return await prisma.$transaction(operation, { isolationLevel });
    } catch (error: any) {
      const sqlState = extractSqlState(error);
      const isRetryable = sqlState === '40001' || sqlState === '40P01' || error?.code === 'P2034';
      if (isRetryable && attempt < maxRetries) {
        attempt++;
        const jitter = Math.random() * 25;
        const delay = initialDelayMs * Math.pow(2, attempt - 1) + jitter;
        await new Promise(resolve => setTimeout(resolve, delay));
        continue;
      }
      throw error;
    }
  }
}
```
**Transaction Purity**: Transaction blocks passed to `runWithRetry` are completely pure of external side effects.

---

## 11. Testing Strategy

- **Unit Testing (Vitest)**: Pure domain functions, state transition guards, wait-time estimation formulas.
- **Integration Testing (Supertest + Real PostgreSQL)**:
  - Multi-client concurrent check-ins on the same appointment asserting exactly 1 succeeds and duplicates fail with `409 Conflict`.
  - Concurrent Call Next calls asserting single active call enforcement.
  - Concurrent provider deactivation vs. booking asserting no bookings commit after deactivation.
  - Partial GiST exclusion testing asserting shift overlap prevention and voided vacancy.
- **Frontend Testing (Vitest + React Testing Library)**: UI state rendering (loading, empty, error), form validation, and accessible interaction patterns.

---

## 12. Security, Privacy, and Layered Audit Immutability

### Guest Walk-In Privacy & Secret Hygiene
- 256-bit CSPRNG tracking secret generated at creation and returned once; stored at rest strictly as SHA-256 hash (Prisma property `trackingTokenHash` mapped to PostgreSQL column `guest_tracking_secret_hash`).
- Header-based authentication (`X-Queue-Tracking-Token`) only on `GET /api/v1/public/queue-tracking`. Query parameters prohibited.
- Application loggers explicitly redact `X-Queue-Tracking-Token`.
- Responses to tracking requests return strictly operational metrics (`tokenNumber` integer, derived display `W-${tokenNumber}`, `status`, `positionInQueue`, `estimatedWaitMinutes`, `assignedRoom`, `sessionStatus`); zero PII.
- Permanent secret revocation upon terminal states (`COMPLETED`, `CANCELLED`). Fresh secret issued if reinstated (`PATIENT_DEPARTED`).

### PostgreSQL Role Separation & Layered Audit Immutability
1. **3-Role Privilege Separation**:
   - `queueless_migrator` (`DATABASE_MIGRATION_URL`): Owns application schema objects and executes Prisma / raw SQL migrations (`CREATE`, `ALTER`, triggers, `btree_gist`).
   - `queueless_app` (`DATABASE_URL`): Non-superuser, non-table-owner runtime role with least-privilege DML grants (`SELECT, INSERT, UPDATE, DELETE` on operational tables, and **`SELECT, INSERT` only** on `audit_events` with `REVOKE UPDATE, DELETE, TRUNCATE ON audit_events FROM queueless_app`). Because `queueless_app` is neither superuser nor table owner, it cannot disable `trg_audit_events_immutable` or alter table triggers.
   - Dedicated shadow database configured for local `prisma migrate dev` migration diffing without granting DDL rights to `queueless_app`.
2. **PostgreSQL Trigger**: `trg_audit_events_immutable` raises an exception with stable message `'Audit records are immutable and cannot be modified or deleted'` (SQLSTATE `P0001`, PostgreSQL default `raise_exception`) on any `UPDATE` or `DELETE`. The application maps to `AUDIT_LOG_IMMUTABLE` only when both SQLSTATE `P0001` and this message contract match, avoiding false-positive mapping of generic `P0001` errors.
3. **Relational Retention & Org-Scoped Access**: `audit_events.organization_id` and `audit_events.actor_user_id` enforce `ON DELETE RESTRICT`. Read access to `GET /api/v1/organizations/:organizationId/audit-events` is strictly limited to active `ORG_ADMIN` members of that organization.
4. **Honest Boundary**: Relational triggers and `queueless_app` least privilege prevent application bugs and runtime tampering, though they cannot protect against database owners or superusers (who can disable triggers via `session_replication_role = replica` or `ALTER TABLE ... DISABLE TRIGGER`). Stronger guarantees require external append-only log shipping or WORM storage.

---

## 13. Event-Driven Evolution: Decoupling AuditEvent from OutboxEvent

- **Phase 1-3**: `audit_events` operates purely as an immutable business audit ledger. No outbox tables or Kafka dependencies are introduced.
- **Phase 4 (Kafka Introduction)**: Introduce a dedicated `outbox_events` table for asynchronous message relay. Domain mutations write to business tables, `audit_events`, and `outbox_events` in the same transaction.
- **Phase 5 (Kafka Connect CDC)**: Debezium captures inserts directly from PostgreSQL WAL logs, streaming events into Kafka topics reliably without dual-write hazards.

---

## 14. Architecture Decision Records (ADR) Index

| ADR ID | Title | Status | Primary Decision |
| :--- | :--- | :--- | :--- |
| **ADR-001** | Modular Monolith Architecture | **Accepted** | Single deployable Node.js/Express modular monolith for Phase 1. |
| **ADR-002** | PostgreSQL, Prisma, and Raw Migrations | **Accepted** | Prisma ORM augmented with custom raw PostgreSQL migrations, exclusion constraints, and 3-role separation. |
| **ADR-003** | React from Day 1 | **Accepted** | Responsive React SPA included from Day 1 as a supporting product layer. |
| **ADR-004** | JWT Authentication and Token Storage | **Accepted** | JWT auth with Argon2id; Option 1 (In-Memory Access Token + `HttpOnly`/`SameSite=Lax` Refresh Cookie + CSRF & rotation reuse detection). |
| **ADR-005** | Appointment and QueueToken Separation | **Accepted** | Distinct entities for scheduled bookings vs. live queue participation. |
| **ADR-006** | Provider-Specific Hybrid FIFO Queues | **Accepted** | Provider-scoped sessions; hybrid FIFO ordering (`createdAt, id` tie-breaker) with one-time priority recall. |
| **ADR-007** | Deferred Kafka & Transactional Outbox | **Accepted** | Synchronous monolith first; OutboxEvent and Kafka introduced in Phase 4. |
| **ADR-008** | Kafka Connect and PostgreSQL CDC | **Accepted** | Debezium streaming from PostgreSQL introduced in Phase 5. |
| **ADR-009** | Local Kubernetes First | **Accepted** | Local Kind/k3s learning in Phase 12; cloud managed clusters optional. |

---

## 15. Phase 0 Exit Criteria Checklist

- [x] Complete domain model, attributes, and constraints defined.
- [x] Full Mermaid ERD documented.
- [x] Appointment, QueueSession, and QueueToken state transition matrices defined *(with two explicitly flagged open Appointment sync items pending owner approval)*.
- [x] Session-closure resolution matrix and reinstatement eligibility matrix defined.
- [x] Provider deactivation row-locking coordination and global lock hierarchy specified.
- [x] Concurrency controls (`READ COMMITTED` + explicit row locks, exclusion constraints, `Start Service` `FOR SHARE`, single active call partial index) detailed.
- [x] API conventions, SQLSTATE mapping table, and Phase 1 endpoint catalog authored.
- [x] Layered `AuditEvent` immutability (`queueless_app` vs `queueless_migrator`) and Phase 4 `OutboxEvent` separation documented.
- [x] ADR-001 through ADR-009 authored in `docs/decisions/`.
- [x] Owner explicitly reviews documentation and approves Phase 0 (approved 2026-11-04; reconciled on 2026-11-27; Phase 1 implementation remains awaiting explicit authorization).

---

## 16. Approval Record

- **Owner Decision:** Approved (Phase 0 baseline `2026-11-04`; documentation-only reconciliation applied `2026-11-27`)
- **Notes:** Phase 0 architecture baseline was reviewed and approved by the project owner on 2026-11-04, with DR-01 through DR-14 and follow-up reconciliation clarifications applied to documentation on 2026-11-27. Two linked `Appointment` synchronization behaviors (on `QueueToken -> COMPLETED` and on `QueueSession` closure resolution) remain explicitly flagged open for owner confirmation. Phase 1 implementation remains awaiting explicit project-owner authorization.
