# QueueLess API Conventions & Endpoint Catalog

**Status:** Approved for Phase 0.

All QueueLess REST APIs follow consistent design conventions, standard error structures, explicit PostgreSQL SQLSTATE mappings, and strict security/privacy boundaries.

---

## 1. Core API Conventions

- **Base Prefix**: `/api/v1/`
- **Transport**: HTTPS required in all environments.
- **Content-Type**: `application/json` for all request and response bodies.
- **Character Encoding**: UTF-8.
- **Date/Time Format**: ISO 8601 UTC strings (`YYYY-MM-DDTHH:mm:ss.sssZ`).
- **Input Validation**: Strictly validated at the boundary using Zod before controller execution.

---

## 2. Standard Response Envelopes

### 2.1 Standard Success Envelope
```json
{
  "data": { ... },
  "meta": { ... } // Optional: pagination, timestamps, or disclaimers
}
```

### 2.2 Standard Error Envelope
```json
{
  "error": {
    "code": "ERROR_CODE_STRING",
    "message": "Human-readable explanation of the error."
  }
}
```

---

## 3. PostgreSQL SQLSTATE Error Mapping

The API error middleware inspects unwrapped database driver errors (`SQLSTATE` and specific constraint name), translating engine violations into deterministic HTTP responses. When executing via Prisma or Prisma driver adapters (`pg`), middleware must unwrap adapter/Prisma error wrappers (e.g., `P2002`, `P2003`, `P2010`, and `cause.code` / `cause.constraint` on `driverAdapterError`) so SQLSTATE codes (`23505`, `23P01`, `23503`, `23514`, `P0001`, `40001`, `40P01`) and PostgreSQL constraint names are reliably detected.

| SQLSTATE | Constraint / Condition Name | Application Error Code | HTTP Status | Response Message |
| :--- | :--- | :--- | :--- | :--- |
| **`23505`** | `uq_queue_tokens_appointment_id` | `APPOINTMENT_ALREADY_HAS_QUEUE_TOKEN` | `409 Conflict` | "This appointment already has an associated queue token." |
| **`23505`** | `single_active_call_per_session` | `ACTIVE_CALL_IN_PROGRESS` | `409 Conflict` | "The provider already has an active patient called or in service." |
| **`23505`** | `org_memberships_user_org_role_key` | `MEMBERSHIP_ALREADY_EXISTS` | `409 Conflict` | "User already holds this role within the organization." |
| **`23505`** | `providers_user_id_organization_id_key` | `PROVIDER_ALREADY_EXISTS` | `409 Conflict` | "User already has a provider profile in this organization." |
| **`23505`** | `users_email_key` | `EMAIL_ALREADY_REGISTERED` | `409 Conflict` | "An account with this email address already exists." |
| **`23P01`** | `uq_appointments_provider_time_exclusion` | `PROVIDER_APPOINTMENT_OVERLAP` | `409 Conflict` | "Provider already has an active appointment in this time window." |
| **`23P01`** | `uq_appointments_patient_time_exclusion` | `PATIENT_APPOINTMENT_OVERLAP` | `409 Conflict` | "Patient already has an overlapping active appointment in this time window." |
| **`23P01`** | `uq_provider_session_time_exclusion` | `PROVIDER_QUEUE_SESSION_OVERLAP` | `409 Conflict` | "Provider already has a queue session scheduled in this time window." |
| **`23503`** | `fk_provider_membership` | `INVALID_PROVIDER_MEMBERSHIP` | `400 Bad Request` | "User does not hold an active PROVIDER membership in this organization." |
| **`23503`** | *(General foreign key violation)* | `RESOURCE_NOT_FOUND` | `404 Not Found` | "Referenced resource does not exist." |
| **`23514`** | `queue_sessions_start_time_end_time_check` | `INVALID_SESSION_TIMES` | `400 Bad Request` | "Session start time must be chronologically earlier than end time." |
| **`23514`** | `queue_tokens_walkin_or_patient_check` | `INVALID_TOKEN_IDENTITY` | `400 Bad Request` | "A token must have valid appointment/patient identity." |
| **`P0001`** (with message contract) | `trg_audit_events_immutable` | `AUDIT_LOG_IMMUTABLE` | `403 Forbidden` | "Audit records cannot be modified or deleted." |
| **`40001`** / **`40P01`** | Serialization failure or deadlock | `TRANSACTION_RETRY_EXHAUSTED` | `503 Service Unavailable` | "System is experiencing high concurrency; please retry your request." |

Key domain-level `409 Conflict` and `429` error codes include `CALLED_TOKEN_PENDING` (cannot pause session while a token is `CALLED`; pause is allowed while `IN_SERVICE`), `ACTIVE_CONSULTATION_IN_PROGRESS` (cannot close session while a token is `IN_SERVICE`), `CALLED_RESPONSE_WINDOW_EXPIRED` (cannot start service once `NOW() >= calledAt + 5 min`), and `RATE_LIMIT_EXCEEDED` (`429 Too Many Requests`).

> [!IMPORTANT]
> **Audit Immutability Trigger Error Identification (`P0001`)**:
> `P0001` is PostgreSQL's generic PL/pgSQL error code for `RAISE EXCEPTION`. The application error middleware must **not** map every `P0001` error to `AUDIT_LOG_IMMUTABLE`. Instead, the application checks both the SQLSTATE and matches the trigger's stable contract error message:
> `error.code === 'P0001' && error.message.includes('Audit records are immutable')`
> Only when both the SQLSTATE and message contract match is the error translated to `403 Forbidden` (`AUDIT_LOG_IMMUTABLE`). Any other `P0001` error from unrelated database triggers or functions is mapped to `500 Internal Server Error` (`INTERNAL_SERVER_ERROR`).

---

## 4. Authentication & Security Headers

### 4.1 Authenticated Users (Patients & Staff)
- Authenticated requests pass short-lived JWT access tokens (15 minutes) via the standard HTTP header:
  `Authorization: Bearer <jwt_access_token>`
  *(Per ADR-004 Option 1: access tokens remain strictly in-memory in the SPA and are never written to `localStorage` or `sessionStorage`; refresh tokens are stored in `HttpOnly`, `SameSite=Lax`, `Path=/api/v1/auth` cookies with `Secure` enforced in non-local/production deployments).*
- Cookie-authenticated endpoints (`POST /api/v1/auth/refresh`, `POST /api/v1/auth/logout`) validate server-side `Origin` / `Referer` against an explicit origin allowlist and verify the synchronizer `X-CSRF-Token` header against the `csrfTokenHash` stored on the refresh-token record (or bootstrap state obtained from `POST /api/v1/auth/csrf/bootstrap`). Invalid or missing CSRF fails with `403 Forbidden` without revoking active refresh-token families.
- Phase 1 applies baseline rate limiting on `login`, `register`, `refresh`, `forgot-password`, `reset-password`, guest walk-in tracking, and public read endpoints (`429 Too Many Requests`, `RATE_LIMIT_EXCEEDED`).
- Scoped staff operations inspect the user's active `OrganizationMembership` (and provider assignment where applicable) for the target organization.

### 4.2 Guest Walk-Ins (Private Token Tracking)
- Guest walk-in tracking requests (`GET /api/v1/public/queue-tracking`) pass the 256-bit CSPRNG tracking secret via a dedicated HTTP header:
  `X-Queue-Tracking-Token: <plaintext_secret>`
- **Security & Hygiene Rules**:
  - The secret is **never accepted via URL query parameters** (`?token=...`), preventing credential leakage into server access logs, proxy logs, and browser referrers.
  - Application loggers (Pino/Winston) and infrastructure proxies must explicitly redact `req.headers['x-queue-tracking-token']`.
  - Hashed at rest using SHA-256 (Prisma property `trackingTokenHash` mapped to PostgreSQL column `guest_tracking_secret_hash`).
  - Terminal states (`COMPLETED`, `CANCELLED`) permanently invalidate the secret (`trackingTokenHash = NULL` / `guest_tracking_secret_hash = NULL`).
  - Responses to `GET /api/v1/public/queue-tracking` are **strictly PII-free** (`tokenNumber` integer, derived display token `W-${tokenNumber}`, `status`, `positionInQueue`, `estimatedWaitMinutes`, `assignedRoom`, `sessionStatus`) and are consumed by periodic polling in Phase 1 (30-second baseline / 10-second active queue views).

---

## 5. Pagination Conventions

For list endpoints returning multiple rows:
- **Query Parameters**: `?page=1&limit=20` (Default `limit=20`, maximum `limit=100`).
- **Response Shape**:
```json
{
  "data": [ ... ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalCount": 85,
    "totalPages": 5
  }
}
```

---

## 6. Phase 1 Endpoint Catalog

### 6.1 Authentication (`/api/v1/auth`)
- `POST /api/v1/auth/register`: Public. Registers a new universal `PATIENT` user (Argon2id password hash).
- `POST /api/v1/auth/login`: Public. Validates credentials (Argon2id), issues in-memory access JWT (15m), sets `HttpOnly`, `SameSite=Lax`, `Path=/api/v1/auth` refresh cookie (7d) with bound CSRF token.
- `POST /api/v1/auth/csrf/bootstrap`: Public / Cookie-aware. Establishes/returns synchronizer-token bootstrap state before cookie-authenticated auth actions on fresh browser context loads.
- `POST /api/v1/auth/refresh`: Cookie + CSRF authenticated (does **not** require `Authorization: Bearer`). Validates `Origin`/`Referer` and `X-CSRF-Token` before acquiring `RefreshToken FOR UPDATE`, performs atomic single-use rotation (`usedAt`, `replacedByTokenId`), and triggers `familyId` revocation + `401` on reuse detection.
- `POST /api/v1/auth/logout`: Cookie + CSRF authenticated (succeeds even when access JWT is expired or absent in memory). Revokes the active refresh-token family and clears auth cookies.
- `POST /api/v1/auth/forgot-password`: Public. Generates 15-minute SHA-256 `PasswordResetToken`, invalidates prior unconsumed reset tokens for the account, and logs reset link via Phase 1 dev-only mechanism.
- `POST /api/v1/auth/reset-password`: Public. Atomically consumes single-use `PasswordResetToken`, updates Argon2id `passwordHash`, and **revokes all active refresh-token families belonging to the user**.

### 6.2 Users & Profiles (`/api/v1/users`)
- `GET /api/v1/users/me`: Authenticated. Returns current user profile and active memberships.
- `PATCH /api/v1/users/me`: Authenticated. Updates current user personal info.

### 6.3 Organizations, Locations & Audit History (`/api/v1/organizations`, `/api/v1/locations`)
- `GET /api/v1/organizations`: Public. Lists active clinics and health centers.
- `GET /api/v1/organizations/:id`: Public. Retrieves organization details.
- `GET /api/v1/organizations/:id/locations`: Public. Lists locations for an organization.
- `POST /api/v1/organizations/:id/locations`: `ORG_ADMIN` only. Creates a clinic location (with IANA timezone).
- `PATCH /api/v1/locations/:id`: `ORG_ADMIN` only. Updates location details (e.g., timezone).
- `GET /api/v1/organizations/:organizationId/audit-events`: `ORG_ADMIN` only (strictly scoped to `:organizationId`). Returns paginated read-only `AuditEvent` records (`entityType`, `entityId`, `action`, `actorUserId`, `createdAt`, `metadata`) from the immutable ledger.

### 6.4 Services, Providers & Availability (`/api/v1/services`, `/api/v1/providers`)
- `GET /api/v1/organizations/:id/services`: Public. Lists services offered by an organization.
- `POST /api/v1/organizations/:id/services`: `ORG_ADMIN` only. Creates a service with `durationMinutes`.
- `GET /api/v1/organizations/:id/providers`: Public. Lists active providers in an organization (including single assigned `locationId`).
- `POST /api/v1/organizations/:id/providers`: `ORG_ADMIN` only. Atomically onboards a provider in `:id` (assigned to a clinic `locationId`): creates a new `User` (or links an existing verified `User` by email without duplicating user identity), inserts/activates `OrganizationMembership` (`role = 'PROVIDER'`), and creates the `Provider` profile. Rejects duplicate provider profiles in the same organization with `409 Conflict` (`PROVIDER_ALREADY_EXISTS`).
- `DELETE /api/v1/organizations/:id/providers/:providerId`: `ORG_ADMIN` only. Coordinated soft-deactivation. Locks `Provider FOR UPDATE`, rejects deactivation if any `SCHEDULED`, `OPEN`, or `PAUSED` `QueueSession` exists, or if any unresolved `CHECKED_IN` appointment (even without a `QueueSession` or past its scheduled end time), future `BOOKED` appointment, or `BOOKED` appointment within its inclusive check-in window (including the 15-minute grace period) exists; existing appointments must be resolved via authorized workflows rather than silently cancelled, moved, or reassigned. Otherwise deactivates `Provider` and `PROVIDER` `OrganizationMembership`.
- `POST /api/v1/providers/:id/services`: `ORG_ADMIN` only. Maps a provider to a service (`ProviderService`).
- `GET /api/v1/providers/:providerId/availability`: Public / Authenticated. Returns active recurring weekly `ProviderAvailability` rules with `effectiveStartDate` and nullable `effectiveEndDate`.
- `PUT /api/v1/providers/:providerId/availability`: `ORG_ADMIN` (or assigned `PROVIDER` if permitted by org policy). Acquires `Provider FOR UPDATE` and updates weekly schedule windows (`dayOfWeek`, `startTimeLocal`, `endTimeLocal`, mandatory `effectiveStartDate`, nullable `effectiveEndDate`); rejects overlapping effective date ranges for the same provider and day of week. Checks active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule and rejects conflicting mutations with `409 Conflict` (affected appointments must be resolved via cancellation or rescheduling first; never silently cancelled, moved, reassigned, or invalidated, and existing `QueueSession` records are never silently modified).
- `GET /api/v1/providers/:providerId/availability-exceptions`: `ORG_ADMIN` or assigned `PROVIDER`. Lists date-level `ProviderAvailabilityException` records (`type = FULL_DAY_CLOSED` with zero child intervals, or `type = CUSTOM_HOURS` with `ProviderAvailabilityExceptionInterval` child intervals replacing recurring availability for that date, `@@unique([providerId, locationId, exceptionDate])`, and optional staff-only `reason`).
- `POST /api/v1/providers/:providerId/availability-exceptions`: `ORG_ADMIN` (or assigned `PROVIDER`). Acquires `Provider FOR UPDATE` and creates a date-specific exception (`exceptionDate`, `type = FULL_DAY_CLOSED` with zero intervals or `type = CUSTOM_HOURS` with one or more `ProviderAvailabilityExceptionInterval` windows replacing recurring availability for that date, optional staff-only `reason`; unique per `(providerId, locationId, exceptionDate)`). Checks active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule and rejects conflicting mutations with `409 Conflict` without silently modifying existing appointments or `QueueSession` records.
- `PATCH /api/v1/providers/:providerId/availability-exceptions/:exceptionId`: `ORG_ADMIN` (or assigned `PROVIDER`). Acquires `Provider FOR UPDATE`, updates an availability exception (`type`, intervals, optional `reason`), checks active `BOOKED` and `CHECKED_IN` appointments, and rejects conflicts with `409 Conflict` without silently modifying appointments or `QueueSession` records.
- `DELETE /api/v1/providers/:providerId/availability-exceptions/:exceptionId`: `ORG_ADMIN` (or assigned `PROVIDER`). Acquires `Provider FOR UPDATE`, removes an availability exception, checks active `BOOKED` and `CHECKED_IN` appointments against the resulting schedule, and rejects conflicts with `409 Conflict` without silently modifying appointments or `QueueSession` records.
- `GET /api/v1/providers/:providerId/available-slots`: Public / Patient. Computes bookable UTC intervals for a date range and `serviceId` from effective recurring weekly availability, minus/modified by `ProviderAvailabilityException`, minus active (`BOOKED`, `CHECKED_IN`) appointments. Strictly excludes private `ProviderAvailabilityException.reason` from public responses.

### 6.5 Appointments (`/api/v1/appointments`)
- `POST /api/v1/appointments`: `PATIENT` or `ORG_ADMIN`. Books an appointment. Acquires `Provider FOR SHARE`, verifies `isActive = TRUE` and effective availability/exceptions, snapshots `serviceDurationMinutesSnapshot`, and relies on GiST exclusions (`uq_appointments_provider_time_exclusion`, `uq_appointments_patient_time_exclusion`).
- `GET /api/v1/appointments/my-appointments`: Authenticated `PATIENT`. Lists user's future and historical bookings.
- `GET /api/v1/appointments/:id`: Authenticated (`PATIENT` owner, assigned `PROVIDER`, or `ORG_ADMIN`).
- `POST /api/v1/appointments/:appointmentId/reschedule`: `PATIENT` owner or `ORG_ADMIN`. Atomically updates `scheduledStartTime` and `scheduledEndTime` in place while `status === 'BOOKED'` for the **same provider and same service only** (cross-provider or cross-service changes require cancel + new booking). Acquires `Provider FOR SHARE -> Appointment FOR UPDATE` and enforces `uq_appointments_provider_time_exclusion` and `uq_appointments_patient_time_exclusion`.
- `POST /api/v1/appointments/:id/cancel`: `PATIENT` owner or `ORG_ADMIN`. Advance cancellation strictly permitted before check-in while in `BOOKED` status. Once checked in (`status = 'CHECKED_IN'`), the live `QueueToken` becomes the operational control; direct cancellation via this endpoint is barred (`400 Bad Request`, `APPOINTMENT_ALREADY_CHECKED_IN`). A checked-in patient who leaves cancels via `POST /api/v1/queue-tokens/:tokenId/cancel` (reason `PATIENT_DEPARTED`), which atomically synchronizes the linked appointment to `CANCELLED`.
- `POST /api/v1/appointments/:id/check-in`: `PATIENT` owner, `ORG_ADMIN`, or assigned `PROVIDER`. Executes check-in inclusively at both boundaries (`scheduledStartTime - 15 minutes <= NOW() <= scheduledStartTime + 15 minutes`). Acquires `QueueSession FOR UPDATE -> Appointment FOR UPDATE`, verifies `QueueSession.status === 'OPEN'`, atomically increments `tokenCounter`, allocates integer `QueueToken.tokenNumber` (rolled back if transaction aborts; derived display `A-${tokenNumber}`; copying `serviceNameSnapshot` and `serviceDurationMinutesSnapshot`), and sets `Appointment -> CHECKED_IN`. Rejects expired check-ins (`NOW() > scheduledStartTime + 15 minutes`) with `400 Bad Request` (`CHECKIN_WINDOW_EXPIRED`). Check-in window does not extend to `scheduledEndTime`.
- `POST /api/v1/appointments/:appointmentId/no-show`: `ORG_ADMIN` or assigned `PROVIDER`. Transitions an unchecked-in `BOOKED` appointment to `NO_SHOW` strictly after the check-in grace deadline (`NOW() > scheduledStartTime + 15 minutes`), with optional nullable `noShowReason` (appointment-specific only).

### 6.6 Queue Sessions (`/api/v1/queue-sessions`)
- `GET /api/v1/organizations/:organizationId/queue-sessions`: Authenticated (`ORG_ADMIN` or `PROVIDER` in organization; filtered clinic views as authorized). Lists `QueueSession` records with filter support (`date`, `status`, `providerId`, `locationId`) and pagination.
- `GET /api/v1/queue-sessions/:sessionId`: Authenticated (`ORG_ADMIN` or assigned `PROVIDER`; scoped operational view). Returns full `QueueSession` state including `openedAt`, `closedAt`, `assignedRoom`, `tokenCounter`, and `overrideReason`.
- `POST /api/v1/organizations/:id/queue-sessions`: `ORG_ADMIN` only. Schedules a session (`SCHEDULED`). Acquires `Provider FOR SHARE`, validates `startTime < endTime` and optional `assignedRoom`, requires mandatory `overrideReason` when the shift falls outside effective recurring availability and applicable date exceptions (not required when within valid availability), and relies on `uq_provider_session_time_exclusion` (`WHERE status != 'VOIDED'`).
- `PATCH /api/v1/queue-sessions/:id/times`: `ORG_ADMIN` only (pre-opening schedule adjustment). Updates `startTime` and `endTime` while `SCHEDULED`.
- `POST /api/v1/queue-sessions/:id/open`: `ORG_ADMIN` or assigned `PROVIDER`. Transitions session `SCHEDULED -> OPEN`, setting `openedAt = NOW()` on first transition to `OPEN`.
- `POST /api/v1/queue-sessions/:id/pause`: `ORG_ADMIN` or assigned `PROVIDER`. Acquires `QueueSession FOR UPDATE`. Rejects with `409 Conflict` (`CALLED_TOKEN_PENDING`) **only** if any token is `CALLED`. Permitted while a token is `IN_SERVICE` (ongoing consultation may finish while `PAUSED`). Transitions `OPEN -> PAUSED`.
- `POST /api/v1/queue-sessions/:id/resume`: `ORG_ADMIN` or assigned `PROVIDER`. Acquires `QueueSession FOR UPDATE`. Transitions `PAUSED -> OPEN` without altering `openedAt`.
- `POST /api/v1/queue-sessions/:id/close`: `ORG_ADMIN` or assigned `PROVIDER`. Executes closure under `QueueSession FOR UPDATE -> Appointment FOR UPDATE (ORDER BY id ASC) -> QueueToken FOR UPDATE (ORDER BY id ASC)`. Verifies zero tokens are `IN_SERVICE` before and after lock acquisition (`409 Conflict`, `ACTIVE_CONSULTATION_IN_PROGRESS`), sets `status = 'CLOSED'` and `closedAt = NOW()`, and deterministically resolves unresolved `QueueToken` rows: `WAITING` -> `UNSERVED_CLINIC_CLOSED`, `CALLED` -> `NO_SHOW_UNRESPONSIVE` (`>= 5m`) or `UNSERVED_CLINIC_CLOSED` (`< 5m`), `SKIPPED` -> `NO_SHOW_UNRESPONSIVE` (`> 30m`) or `UNSERVED_CLINIC_CLOSED` (`<= 30m`). Walk-in tokens invalidate guest secrets on terminal transition. **[OPEN DESIGN ITEM - Pending Owner Approval]**: Exact linked `Appointment` status synchronization when session closure resolves tokens to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE`.
- `POST /api/v1/queue-sessions/:id/void`: `ORG_ADMIN` only. Voids a pre-operational session (`SCHEDULED -> VOIDED`). Guarded by `tokenCounter === 0` (zero tokens created or served).
- `GET /api/v1/queue-sessions/:id/public-display`: Public. Returns anonymized display board data (`tokenNumber` integer, derived `A-${tokenNumber}` / `W-${tokenNumber}` display token, `status`, `assignedRoom`). Zero PII.

### 6.7 Queue Tokens (`/api/v1/queue-tokens`, `/api/v1/public/queue-tracking`)
- `POST /api/v1/queue-sessions/:sessionId/walk-ins`: `ORG_ADMIN` or assigned `PROVIDER` (staff/kiosk). Locks `QueueSession FOR UPDATE`, verifies `status === 'OPEN'`, atomically increments `tokenCounter`, allocates integer `QueueToken.tokenNumber` (rolled back on transaction failure; derived display `W-${tokenNumber}`), snapshots `serviceNameSnapshot` and `serviceDurationMinutesSnapshot` from `Service`, and creates a `WAITING` walk-in `QueueToken`. If `patientUserId` is omitted (guest walk-in), returns the plaintext 256-bit `trackingSecret` once and stores only SHA-256 `trackingTokenHash` (PostgreSQL `guest_tracking_secret_hash`).
- `GET /api/v1/public/queue-tracking`: Public (Header Auth via `X-Queue-Tracking-Token`). Returns strictly PII-free operational status (`tokenNumber` integer, derived display `W-${tokenNumber}`, `status`, `positionInQueue`, `estimatedWaitMinutes`, `assignedRoom`, `sessionStatus`) and dynamic wait estimate (`Remaining Active Estimate + SUM(serviceDurationMinutesSnapshot ahead)`). Presented explicitly as an estimate, not a guarantee.
- `GET /api/v1/queue-tokens/:tokenId/tracking`: Authenticated `PATIENT` (token owner only). Returns patient-authorized queue tracking status and dynamic wait estimate for the registered patient's `QueueToken`.
- `GET /api/v1/queue-tokens/my-active`: Authenticated `PATIENT`. Lists active queue tokens and wait estimates for the logged-in patient.
- `POST /api/v1/queue-sessions/:id/call-next`: `ORG_ADMIN` or assigned `PROVIDER`. Serializes on `QueueSession FOR UPDATE`, verifies `session.status === 'OPEN'` and zero tokens in `CALLED` or `IN_SERVICE`, then selects next eligible token via:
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
  Consumes `priority_next = FALSE`, sets `status = 'CALLED'`, `called_at = NOW()`. Backstopped by `single_active_call_per_session`.
- `POST /api/v1/queue-tokens/:tokenId/start-service`: Assigned `PROVIDER` only. Acquires `QueueSession FOR SHARE -> QueueToken FOR UPDATE`. Enforces guard precedence: rejects if `QueueSession.status !== 'OPEN'` (`QUEUE_SESSION_CLOSED` / `QUEUE_SESSION_PAUSED`), rejects if `token.status !== 'CALLED'` (`TOKEN_NOT_CALLED`), and rejects if `NOW() >= calledAt + 5 minutes` (`409 Conflict`, `CALLED_RESPONSE_WINDOW_EXPIRED`). Transitions `CALLED -> IN_SERVICE` and sets `service_started_at = NOW()`.
- `POST /api/v1/queue-tokens/:tokenId/complete`: Assigned `PROVIDER` only. Permitted while `QueueSession` is `OPEN` or `PAUSED` (DR-12 ongoing consultation may finish while `PAUSED`). Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` (no `QueueSession` lock required: `Session Closure` blocks while `IN_SERVICE`, and `Pause` permits `IN_SERVICE` completion). Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')` after locking, transitions `IN_SERVICE -> COMPLETED`, sets `completed_at = NOW()`, vacates active call slot, and invalidates any guest tracking secret. **[OPEN DESIGN ITEM - Pending Owner Approval]**: Exact linked `Appointment` status synchronization on token `COMPLETED`.
- `POST /api/v1/queue-tokens/:tokenId/abort-consultation`: `ORG_ADMIN` or assigned `PROVIDER`. Permitted while `QueueSession` is `OPEN` or `PAUSED`. Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` (no `QueueSession` lock required: `Session Closure` blocks while `IN_SERVICE`, and `Pause` allows `IN_SERVICE` aborts). Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')` after locking, transitions active consultation token `IN_SERVICE -> CANCELLED` (`CONSULTATION_ABORTED`), vacates active call slot, invalidates any guest tracking secret, and synchronizes linked `Appointment -> CANCELLED`.
- `POST /api/v1/queue-tokens/:tokenId/skip`: `ORG_ADMIN` or assigned `PROVIDER`. Permitted while `QueueSession` is `OPEN`, `token.status === 'CALLED'`, and `NOW() >= calledAt + 5 minutes` (`CALLED_RESPONSE_WINDOW_MINUTES = 5`). Locks `QueueToken FOR UPDATE` (no `QueueSession` lock needed: `Pause` is barred by `CALLED_TOKEN_PENDING`, and concurrent `Session Closure` locks `QueueToken` rows `FOR UPDATE` in `ORDER BY id ASC`). Revalidates `token.status === 'CALLED'`, `NOW() >= calledAt + 5 minutes`, and `QueueSession.status === 'OPEN'` under lock; transitions `CALLED -> SKIPPED`, sets `skipped_at = NOW()`, vacates active call slot; linked appointment remains `CHECKED_IN`.
- `POST /api/v1/queue-tokens/:tokenId/recall`: `ORG_ADMIN` or assigned `PROVIDER`. Permitted while `QueueSession` is `OPEN`. Locks `QueueSession FOR UPDATE -> QueueToken FOR UPDATE` (serializes against concurrent `Pause`, `Close`, and `Call Next`). Revalidates `QueueSession.status === 'OPEN'`, `token.status === 'SKIPPED'`, `recallCount < 1`, and `NOW() <= skippedAt + 30 minutes` (`SKIPPED_RETURN_WINDOW_MINUTES = 30`). Sets `status = 'WAITING'`, `priorityNext = TRUE`, `recallCount = 1`, `recalledAt = NOW()`. Beyond 30 minutes (`NOW() > skippedAt + 30 minutes`), recall is rejected (`RECALL_WINDOW_EXPIRED`).
- `POST /api/v1/queue-tokens/:tokenId/no-show`: `ORG_ADMIN` or assigned `PROVIDER`. Permitted while `QueueSession` is `OPEN`, `token.status === 'SKIPPED'`, and **`NOW() > skippedAt + 30 minutes`**. Acquires `QueueSession FOR SHARE -> Appointment FOR UPDATE (if linked) -> QueueToken FOR UPDATE`, holding the shared `QueueSession` lock until transaction commit so concurrent `Pause` or `Session Closure` (`QueueSession FOR UPDATE`) cannot change the session state mid-operation while preserving appointment-before-token ordering. Revalidates `QueueSession.status === 'OPEN'`, `token.status === 'SKIPPED'`, and `NOW() > skippedAt + 30 minutes` under lock (if `Session Closure` or `Pause` committed first, fails cleanly with `409`). Transitions token `SKIPPED -> CANCELLED` (`NO_SHOW_UNRESPONSIVE`), invalidates any guest tracking secret, and atomically synchronizes linked `Appointment -> NO_SHOW`. (Distinct from `POST /api/v1/appointments/:appointmentId/no-show` for unchecked-in `BOOKED` appointments).
- `POST /api/v1/queue-tokens/:tokenId/cancel`: `PATIENT` owner, `ORG_ADMIN`, or assigned `PROVIDER`. Permitted while session is `OPEN` or `PAUSED` (`WAITING` / `SKIPPED`) and while `OPEN` (`CALLED`). Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` (same order as `Session Closure`). Revalidates `token.status IN ('WAITING', 'CALLED', 'SKIPPED')` and `QueueSession.status IN ('OPEN', 'PAUSED')` after locking (aborts with `409` if `Session Closure` locked/closed the session first). Transitions token to `CANCELLED` (`PATIENT_DEPARTED`), synchronizes linked `Appointment -> CANCELLED`, invalidates any guest tracking secret, and records audit events.
- `POST /api/v1/queue-tokens/:tokenId/reinstate`: `ORG_ADMIN` or assigned `PROVIDER`. Permitted while `QueueSession` is `OPEN` only. Follows global lock hierarchy (`QueueSession FOR UPDATE -> Appointment FOR UPDATE -> QueueToken FOR UPDATE`), serializing against concurrent `Pause` and `Close`. Revalidates `QueueSession.status === 'OPEN'`, `token.status === 'CANCELLED'`, **`reason === 'PATIENT_DEPARTED'` only**, and `reinstatementCount < 2`. Restores token to `WAITING` at ordinary queue tail (`queue_order_time = NOW()`), increments `reinstatementCount`, synchronizes linked `Appointment -> CHECKED_IN`, and generates fresh guest tracking secret if guest walk-in.
