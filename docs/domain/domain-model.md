# QueueLess Domain Model & State Specifications

**Status:** Approved for Phase 0.

---

## 1. Core Domain Entities & Attributes

### 1.1 User (Identity Aggregate)
Represents a real human user on the platform. All users have universal patient capabilities by default.
- `id`: UUID (Primary Key, default: `gen_random_uuid()`)
- `email`: VARCHAR(255) (Unique, lowercase, indexed)
- `passwordHash`: VARCHAR(255) (Argon2id hash)
- `firstName`: VARCHAR(100)
- `lastName`: VARCHAR(100)
- `phone`: VARCHAR(20) (Nullable)
- `createdAt`: TIMESTAMPTZ (Default: `NOW()`)
- `updatedAt`: TIMESTAMPTZ (Default: `NOW()`)

### 1.2 Organization
Represents an independent healthcare center or clinic network.
- `id`: UUID (Primary Key)
- `name`: VARCHAR(255) (Unique)
- `slug`: VARCHAR(100) (Unique, URL-friendly)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ

### 1.3 OrganizationMembership
Scopes staff authorization for a user within an organization. A user may hold multiple roles within the same organization.
- `id`: UUID (Primary Key)
- `userId`: UUID (Foreign Key -> `User.id`, `ON DELETE CASCADE`)
- `organizationId`: UUID (Foreign Key -> `Organization.id`, `ON DELETE CASCADE`)
- `role`: Enum (`ORG_ADMIN`, `PROVIDER`)
- `isActive`: BOOLEAN (Default: `TRUE`)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints**:
  - `@@unique([userId, organizationId, role])`

### 1.4 Location
A physical clinic building or branch operated by an organization.
- `id`: UUID (Primary Key)
- `organizationId`: UUID (Foreign Key -> `Organization.id`, `ON DELETE CASCADE`)
- `name`: VARCHAR(255)
- `timezone`: VARCHAR(50) (IANA timezone string, e.g. `'Asia/Kolkata'`)
- `address`: TEXT (Nullable)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ

### 1.5 Provider
An organization-scoped professional profile for a clinician. One location per provider in Phase 1.
- `id`: UUID (Primary Key)
- `userId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`)
- `organizationId`: UUID (Foreign Key -> `Organization.id`, `ON DELETE RESTRICT`)
- `locationId`: UUID (Foreign Key -> `Location.id`, `ON DELETE RESTRICT`)
- `role`: VARCHAR(20) (Fixed check discriminator: `CHECK (role = 'PROVIDER')`, Default: `'PROVIDER'`)
- `title`: VARCHAR(100) (e.g. "MD, Cardiologist")
- `bio`: TEXT (Nullable)
- `isActive`: BOOLEAN (Default: `TRUE`)
- `deactivatedAt`: TIMESTAMPTZ (Nullable)
- `deactivatedByUserId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`, Nullable)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints**:
  - `@@unique([userId, organizationId])`
  - Composite Foreign Key: `FOREIGN KEY (userId, organizationId, role) REFERENCES OrganizationMembership(userId, organizationId, role) ON DELETE RESTRICT`

### 1.6 Service
A medical or consultative service offered by the clinic.
- `id`: UUID (Primary Key)
- `organizationId`: UUID (Foreign Key -> `Organization.id`, `ON DELETE CASCADE`)
- `name`: VARCHAR(255)
- `durationMinutes`: INT (Duration in minutes, e.g. 15, 30, 45; `CHECK (durationMinutes > 0)`)
- `description`: TEXT (Nullable)
- `isActive`: BOOLEAN (Default: `TRUE`)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ

### 1.7 ProviderService
Join entity linking providers to the specific services they are authorized to offer.
- `id`: UUID (Primary Key)
- `providerId`: UUID (Foreign Key -> `Provider.id`, `ON DELETE CASCADE`)
- `serviceId`: UUID (Foreign Key -> `Service.id`, `ON DELETE CASCADE`)
- `createdAt`: TIMESTAMPTZ
- **Constraints**:
  - `@@unique([providerId, serviceId])`

### 1.8 ProviderAvailability
Recurring weekly availability intervals for a provider at their assigned location. Multiple intervals per day are permitted. Separate from `QueueSession`.
- `id`: UUID (Primary Key)
- `providerId`: UUID (Foreign Key -> `Provider.id`, `ON DELETE CASCADE`)
- `locationId`: UUID (Foreign Key -> `Location.id`, `ON DELETE CASCADE`)
- `dayOfWeek`: INT (`CHECK (dayOfWeek BETWEEN 0 AND 6)`)
- `startTime`: TIME (Local wall-clock time in `Location.timezone`, e.g. `'09:00:00'`)
- `endTime`: TIME (Local wall-clock time in `Location.timezone`, e.g. `'17:00:00'`)
- `effectiveStartDate`: DATE (Mandatory local calendar start date)
- `effectiveEndDate`: DATE (Nullable local calendar end date; `NULL` indicates open-ended)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints & Rules**:
  - `CHECK (startTime < endTime)` (No overnight availability intervals in Phase 1; intervals must start and end on the same local calendar date).
  - `CHECK (effectiveEndDate IS NULL OR effectiveStartDate <= effectiveEndDate)`
  - Effective date ranges must not overlap for the same `(providerId, locationId, dayOfWeek)` on overlapping time intervals (and active `BOOKED` or `CHECKED_IN` appointments conflicting with availability mutations are rejected with `HTTP 409`; existing appointments are never silently cancelled, invalidated, moved, or reassigned).
  - **DST Resolution Rules**: Resolve local intervals using `Location.timezone` (IANA). Nonexistent local times move forward by the DST gap duration; ambiguous starts use the earlier occurrence; ambiguous ends use the later occurrence. If resolved UTC `end <= start`, that occurrence is unavailable and a validation issue is logged. Service duration is elapsed UTC time; changing location timezone does not silently alter existing appointments.

### 1.8b ProviderAvailabilityException
Date-level availability override parent record. At most one parent exception exists per provider, location, and local calendar date.
- `id`: UUID (Primary Key)
- `providerId`: UUID (Foreign Key -> `Provider.id`, `ON DELETE CASCADE`)
- `locationId`: UUID (Foreign Key -> `Location.id`, `ON DELETE CASCADE`)
- `exceptionDate`: DATE (Local calendar date in `Location.timezone`)
- `type`: Enum (`FULL_DAY_CLOSED`, `CUSTOM_HOURS`)
- `reason`: VARCHAR(255) (Nullable, optional, staff-only; not exposed to patients)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints & Rules**:
  - `@@unique([providerId, locationId, exceptionDate])`
  - `FULL_DAY_CLOSED` must have zero `ProviderAvailabilityExceptionInterval` child rows.
  - `CUSTOM_HOURS` requires one or more `ProviderAvailabilityExceptionInterval` child rows and replaces recurring `ProviderAvailability` entirely for that date (custom intervals are never merged with recurring intervals).

### 1.8c ProviderAvailabilityExceptionInterval
Child time intervals belonging to a `CUSTOM_HOURS` `ProviderAvailabilityException`.
- `id`: UUID (Primary Key)
- `exceptionId`: UUID (Foreign Key -> `ProviderAvailabilityException.id`, `ON DELETE CASCADE`)
- `startTime`: TIME (Local wall-clock time in `Location.timezone`)
- `endTime`: TIME (Local wall-clock time in `Location.timezone`)
- `createdAt`: TIMESTAMPTZ
- **Constraints**:
  - `CHECK (startTime < endTime)` (Same local calendar date; no overnight intervals in Phase 1; non-overlapping within the parent exception).

### 1.9 Appointment
A scheduled calendar booking between a patient and a provider. Booking does not require an existing `QueueSession`. Rescheduling is restricted to the same provider and service in Phase 1.
- `id`: UUID (Primary Key)
- `patientId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`)
- `providerId`: UUID (Foreign Key -> `Provider.id`, `ON DELETE RESTRICT`)
- `serviceId`: UUID (Foreign Key -> `Service.id`, `ON DELETE RESTRICT`)
- `locationId`: UUID (Foreign Key -> `Location.id`, `ON DELETE RESTRICT`)
- `serviceDurationMinutesSnapshot`: INT (Service duration snapshotted at booking; `CHECK (serviceDurationMinutesSnapshot > 0)`)
- `scheduledStartTime`: TIMESTAMPTZ (UTC instant)
- `scheduledEndTime`: TIMESTAMPTZ (UTC instant)
- `status`: Enum (`BOOKED`, `CHECKED_IN`, `CANCELLED`, `NO_SHOW`, `COMPLETED`)
- `cancellationReason`: VARCHAR(255) (Nullable)
- `cancelledAt`: TIMESTAMPTZ (Nullable)
- `noShowReason`: VARCHAR(255) (Nullable; must describe appointment-specific no-show circumstances, e.g. missed check-in deadline, never `QueueToken` response/return outcomes)
- `reinstatedAt`: TIMESTAMPTZ (Nullable)
- `reinstatementReason`: VARCHAR(255) (Nullable)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints**:
  - `CHECK (scheduledStartTime < scheduledEndTime)`
  - PostgreSQL `btree_gist` Provider Overlap Exclusion (`SQLSTATE 23P01`):
    `ALTER TABLE appointments ADD CONSTRAINT uq_appointments_provider_time_exclusion EXCLUDE USING gist (provider_id WITH =, tstzrange(scheduled_start_time, scheduled_end_time, '[)') WITH &&) WHERE (status IN ('BOOKED', 'CHECKED_IN'))`
  - PostgreSQL `btree_gist` Patient Overlap Exclusion (`SQLSTATE 23P01`):
    `ALTER TABLE appointments ADD CONSTRAINT uq_appointments_patient_time_exclusion EXCLUDE USING gist (patient_id WITH =, tstzrange(scheduled_start_time, scheduled_end_time, '[)') WITH &&) WHERE (status IN ('BOOKED', 'CHECKED_IN'))`

### 1.10 QueueSession
A provider's active shift queue at a location on a specific date. Supports mixed services.
- `id`: UUID (Primary Key)
- `providerId`: UUID (Foreign Key -> `Provider.id`, `ON DELETE RESTRICT`)
- `locationId`: UUID (Foreign Key -> `Location.id`, `ON DELETE RESTRICT`)
- `sessionDate`: DATE (Local calendar date in clinic timezone)
- `startTime`: TIMESTAMPTZ (Exact UTC planned shift window start)
- `endTime`: TIMESTAMPTZ (Exact UTC planned shift window end)
- `status`: Enum (`SCHEDULED`, `OPEN`, `PAUSED`, `CLOSED`, `VOIDED`)
- `openedAt`: TIMESTAMPTZ (Nullable; set to actual UTC time on first `SCHEDULED -> OPEN`, preserved across pause/resume; `NULL` in `SCHEDULED`/`VOIDED`, set in `OPEN`/`PAUSED`/`CLOSED`)
- `closedAt`: TIMESTAMPTZ (Nullable; set atomically on `CLOSED`; `NULL` in `SCHEDULED`/`VOIDED`/`OPEN`/`PAUSED`)
- `assignedRoom`: VARCHAR(50) (Nullable; consultation room or counter label)
- `tokenCounter`: INT (Default: `0`, `NOT NULL`; shared monotonic integer counter for appointment and walk-in tokens, incremented atomically via `UPDATE ... RETURNING` only after confirming `OPEN`; aborted transactions roll back the increment; committed numbers are never reused and pause/resume does not reset `tokenCounter`)
- `overrideReason`: VARCHAR(255) (Nullable; mandatory when `ORG_ADMIN` schedules outside effective recurring `ProviderAvailability` and applicable `ProviderAvailabilityException` rules; not required when within valid availability)
- `voidedAt`: TIMESTAMPTZ (Nullable)
- `voidedByUserId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`, Nullable)
- `voidReason`: VARCHAR(255) (Nullable)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints**:
  - `CHECK (startTime < endTime)`
  - PostgreSQL `btree_gist` Range Exclusion (`SQLSTATE 23P01`):
    `ALTER TABLE queue_sessions ADD CONSTRAINT uq_provider_session_time_exclusion EXCLUDE USING gist (provider_id WITH =, tstzrange(start_time, end_time, '[)') WITH &&) WHERE (status != 'VOIDED')`

### 1.11 QueueToken
Actual physical participation in an active live queue.
- `id`: UUID (Primary Key)
- `queueSessionId`: UUID (Foreign Key -> `QueueSession.id`, `ON DELETE RESTRICT`)
- `serviceId`: UUID (Foreign Key -> `Service.id`, `ON DELETE RESTRICT`)
- `appointmentId`: UUID (Foreign Key -> `Appointment.id`, `ON DELETE RESTRICT`, Nullable)
- `patientUserId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`, Nullable, `@map("patient_user_id")`)
- `walkinName`: VARCHAR(100) (Nullable; populated for guest walk-ins)
- `walkinPhone`: VARCHAR(20) (Nullable; populated for guest walk-ins)
- `tokenNumber`: INT (Persisted sequential integer allocated from `QueueSession.tokenCounter`, `NOT NULL`, `@map("token_number")`; display token derived at API/presentation layer as `A-${tokenNumber}` for appointment-linked tokens or `W-${tokenNumber}` for walk-ins)
- `trackingTokenHash`: VARCHAR(64) (SHA-256 hash of 256-bit guest tracking secret, Nullable, Indexed, `@map("guest_tracking_secret_hash")`)
- `serviceNameSnapshot`: VARCHAR(255) (Service name snapshotted at creation, `@map("service_name")`)
- `serviceDurationMinutesSnapshot`: INT (Service duration snapshotted at creation, `@map("service_duration_minutes")`)
- `status`: Enum (`WAITING`, `CALLED`, `IN_SERVICE`, `COMPLETED`, `SKIPPED`, `CANCELLED`)
- `priorityNext`: BOOLEAN (Default: `FALSE`)
- `recallCount`: INT (Default: `0`, maximum: `1`)
- `reinstatementCount`: INT (Default: `0`, maximum: `2`)
- `checkInTime`: TIMESTAMPTZ (Immutable original arrival timestamp)
- `queueOrderTime`: TIMESTAMPTZ (Operational queue sort timestamp; initialized to `checkInTime`, reset to `NOW()` on reinstatement)
- `calledAt`: TIMESTAMPTZ (Nullable)
- `serviceStartedAt`: TIMESTAMPTZ (Nullable)
- `completedAt`: TIMESTAMPTZ (Nullable)
- `skippedAt`: TIMESTAMPTZ (Nullable)
- `recalledAt`: TIMESTAMPTZ (Nullable)
- `cancelledAt`: TIMESTAMPTZ (Nullable)
- `cancellationReason`: VARCHAR(255) (Nullable)
- `reinstatedAt`: TIMESTAMPTZ (Nullable)
- `reinstatedByUserId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`, Nullable)
- `reinstatementReason`: VARCHAR(255) (Nullable)
- `createdAt`: TIMESTAMPTZ
- `updatedAt`: TIMESTAMPTZ
- **Constraints**:
  - `@unique(map: "uq_queue_tokens_appointment_id")` on `appointmentId` (Prisma `@unique`, not a partial unique index; permits multiple `NULL` walk-ins; `SQLSTATE 23505` -> `APPOINTMENT_ALREADY_HAS_QUEUE_TOKEN`)
  - `@@unique([queueSessionId, tokenNumber])`
  - `CHECK ((patient_user_id IS NOT NULL AND walkin_name IS NULL) OR (patient_user_id IS NULL AND walkin_name IS NOT NULL))`
  - Partial Unique Index:
    `CREATE UNIQUE INDEX single_active_call_per_session ON queue_tokens(queue_session_id) WHERE status IN ('CALLED', 'IN_SERVICE')`

### 1.12 AuditEvent
Immutable append-only audit ledger recording business history. Written atomically with the business operation (audit insertion failure rolls back the business operation). Separate from `OutboxEvent` (Phase 4).
- `id`: UUID (Primary Key, default: `gen_random_uuid()`)
- `organizationId`: UUID (Foreign Key -> `Organization.id`, `ON DELETE RESTRICT`)
- `aggregateType`: VARCHAR(50) (e.g. `'APPOINTMENT'`, `'QUEUE_TOKEN'`, `'QUEUE_SESSION'`, `'PROVIDER'`)
- `aggregateId`: UUID (Indexed)
- `eventName`: VARCHAR(100) (Standardized domain event name)
- `actorUserId`: UUID (Foreign Key -> `User.id`, `ON DELETE RESTRICT`, Nullable)
- `actorRole`: VARCHAR(50) (`'PATIENT'`, `'PROVIDER'`, `'ORG_ADMIN'`, `'SYSTEM'`, `'GUEST'`)
- `reason`: VARCHAR(255) (Nullable)
- `metadata`: JSONB (Default: `'{}'`)
- `createdAt`: TIMESTAMPTZ (Default: `NOW()`)
- **Constraints & DB Role Rules**:
  - Database Trigger: `trg_audit_events_immutable` raises an exception with stable error message `'Audit records are immutable and cannot be modified or deleted'` (SQLSTATE `P0001`, or verified custom SQLSTATE) on any `UPDATE` or `DELETE`. The application error layer verifies both the SQLSTATE and matches the stable message contract (or verified custom SQLSTATE) before translating to `403 Forbidden` (`AUDIT_LOG_IMMUTABLE`), avoiding false-positive mapping of generic `P0001` errors. Triggers protect against application logic bugs, but do not prevent alterations by database superusers or database owners.
  - Runtime DB Role: `queueless_app` has `SELECT` and `INSERT` only on `audit_events` (`REVOKE UPDATE, DELETE, TRUNCATE`), cannot alter schema or own the audit table, and holds no `SUPERUSER`, `CREATEDB`, `CREATEROLE`, or `BYPASSRLS` privileges.

### 1.13 RefreshToken
Persisted rotating refresh-token sessions and synchronizer CSRF hashes for ADR-004 Option 1.
- `id`: UUID (Primary Key)
- `userId`: UUID (Foreign Key -> `User.id`, `ON DELETE CASCADE`)
- `tokenHash`: VARCHAR(64) (SHA-256 hash, Unique)
- `familyId`: UUID (Indexed; groups rotated tokens in a login session)
- `csrfTokenHash`: VARCHAR(64) (SHA-256 hash of active synchronizer CSRF token)
- `expiresAt`: TIMESTAMPTZ (7 days from family creation / rotation policy)
- `usedAt`: TIMESTAMPTZ (Nullable; set atomically upon one-time rotation; consumed rows retained for reuse detection)
- `revokedAt`: TIMESTAMPTZ (Nullable; set across family on logout, password reset, or reuse detection)
- `replacedByTokenId`: UUID (Nullable Self-FK -> `RefreshToken.id`, `ON DELETE SET NULL`)
- `createdAt`: TIMESTAMPTZ

### 1.14 PasswordResetToken
One-time password reset tokens (dev-only log in Phase 1; no real email delivery).
- `id`: UUID (Primary Key)
- `userId`: UUID (Foreign Key -> `User.id`, `ON DELETE CASCADE`)
- `tokenHash`: VARCHAR(64) (SHA-256 hash only, Unique)
- `expiresAt`: TIMESTAMPTZ (15 minutes from creation)
- `usedAt`: TIMESTAMPTZ (Nullable; set upon password reset completion)
- `revokedAt`: TIMESTAMPTZ (Nullable; set on prior outstanding tokens when a new reset request is created)
- `createdAt`: TIMESTAMPTZ

---

## 2. Mermaid Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    ORGANIZATION ||--o{ LOCATION : operates
    ORGANIZATION ||--o{ SERVICE : defines
    ORGANIZATION ||--o{ ORGANIZATION_MEMBERSHIP : employs
    ORGANIZATION ||--o{ PROVIDER : scopes
    ORGANIZATION ||--o{ AUDIT_EVENT : contains

    USER ||--o{ ORGANIZATION_MEMBERSHIP : holds
    USER ||--o{ PROVIDER : profiles
    USER ||--o{ APPOINTMENT : books
    USER ||--o{ QUEUE_TOKEN : queues
    USER ||--o{ REFRESH_TOKEN : authenticates
    USER ||--o{ PASSWORD_RESET_TOKEN : resets
    USER ||--o{ AUDIT_EVENT : acts

    LOCATION ||--o{ PROVIDER : bases
    LOCATION ||--o{ PROVIDER_AVAILABILITY : hosts
    LOCATION ||--o{ PROVIDER_AVAILABILITY_EXCEPTION : schedules
    LOCATION ||--o{ APPOINTMENT : venues
    LOCATION ||--o{ QUEUE_SESSION : accommodates

    PROVIDER ||--o{ PROVIDER_SERVICE : offers
    PROVIDER ||--o{ PROVIDER_AVAILABILITY : defines
    PROVIDER ||--o{ PROVIDER_AVAILABILITY_EXCEPTION : overrides
    PROVIDER ||--o{ APPOINTMENT : consults
    PROVIDER ||--o{ QUEUE_SESSION : conducts

    PROVIDER_AVAILABILITY_EXCEPTION ||--o{ PROVIDER_AVAILABILITY_EXCEPTION_INTERVAL : contains

    SERVICE ||--o{ PROVIDER_SERVICE : qualified
    SERVICE ||--o{ APPOINTMENT : delivers
    SERVICE ||--o{ QUEUE_TOKEN : snapshots

    APPOINTMENT |o--o| QUEUE_TOKEN : produces
    QUEUE_SESSION ||--o{ QUEUE_TOKEN : manages
    REFRESH_TOKEN |o--o| REFRESH_TOKEN : rotates

    ORGANIZATION {
        uuid id PK
        string name UK
        string slug UK
    }

    USER {
        uuid id PK
        string email UK
        string passwordHash
        string firstName
        string lastName
    }

    ORGANIZATION_MEMBERSHIP {
        uuid id PK
        uuid userId FK
        uuid organizationId FK
        enum role "ORG_ADMIN, PROVIDER"
        boolean isActive
    }

    PROVIDER {
        uuid id PK
        uuid userId FK
        uuid organizationId FK
        uuid locationId FK
        string role "CHECK role='PROVIDER'"
        boolean isActive
    }

    LOCATION {
        uuid id PK
        uuid organizationId FK
        string name
        string timezone
    }

    SERVICE {
        uuid id PK
        uuid organizationId FK
        string name
        int durationMinutes
        boolean isActive
    }

    PROVIDER_SERVICE {
        uuid id PK
        uuid providerId FK
        uuid serviceId FK
    }

    PROVIDER_AVAILABILITY {
        uuid id PK
        uuid providerId FK
        uuid locationId FK
        int dayOfWeek
        time startTime
        time endTime
        date effectiveStartDate
        date effectiveEndDate
    }

    PROVIDER_AVAILABILITY_EXCEPTION {
        uuid id PK
        uuid providerId FK
        uuid locationId FK
        date exceptionDate
        enum type "FULL_DAY_CLOSED, CUSTOM_HOURS"
        string reason
    }

    PROVIDER_AVAILABILITY_EXCEPTION_INTERVAL {
        uuid id PK
        uuid exceptionId FK
        time startTime
        time endTime
    }

    APPOINTMENT {
        uuid id PK
        uuid patientId FK
        uuid providerId FK
        uuid serviceId FK
        uuid locationId FK
        int serviceDurationMinutesSnapshot
        timestamptz scheduledStartTime
        timestamptz scheduledEndTime
        enum status "BOOKED, CHECKED_IN, CANCELLED, NO_SHOW, COMPLETED"
        string noShowReason
    }

    QUEUE_SESSION {
        uuid id PK
        uuid providerId FK
        uuid locationId FK
        date sessionDate
        timestamptz startTime
        timestamptz endTime
        enum status "SCHEDULED, OPEN, PAUSED, CLOSED, VOIDED"
        timestamptz openedAt
        timestamptz closedAt
        string assignedRoom
        int tokenCounter
        string overrideReason
    }

    QUEUE_TOKEN {
        uuid id PK
        uuid queueSessionId FK
        uuid serviceId FK
        uuid appointmentId FK
        uuid patientUserId FK
        int tokenNumber
        string trackingTokenHash
        string serviceNameSnapshot
        int serviceDurationMinutesSnapshot
        enum status "WAITING, CALLED, IN_SERVICE, COMPLETED, SKIPPED, CANCELLED"
        boolean priorityNext
        int recallCount
        int reinstatementCount
        timestamptz queueOrderTime
    }

    AUDIT_EVENT {
        uuid id PK
        uuid organizationId FK
        string aggregateType
        uuid aggregateId
        string eventName
        uuid actorUserId FK
        string actorRole
        string reason
        jsonb metadata
    }

    REFRESH_TOKEN {
        uuid id PK
        uuid userId FK
        string tokenHash UK
        uuid familyId
        string csrfTokenHash
        timestamptz expiresAt
        timestamptz usedAt
        timestamptz revokedAt
        uuid replacedByTokenId FK
    }

    PASSWORD_RESET_TOKEN {
        uuid id PK
        uuid userId FK
        string tokenHash UK
        timestamptz expiresAt
        timestamptz usedAt
        timestamptz revokedAt
    }
```

---

## 3. Comprehensive State Transition Matrices

### 3.1 Appointment Lifecycle Matrix

The check-in window is inclusive at both boundaries (`scheduledStartTime - 15 minutes <= NOW() <= scheduledStartTime + 15 minutes`, `APPOINTMENT_CHECKIN_GRACE_MINUTES = 15`). The check-in window **never** extends to `scheduledEndTime`. Strictly after the upper boundary (`NOW() > scheduledStartTime + 15 minutes`), an unchecked-in `BOOKED` appointment may transition to `NO_SHOW` (`POST /api/v1/appointments/:appointmentId/no-show`) with optional nullable `noShowReason`.

**Explicitly Open Design Items (Pending Owner Approval):**
1. **Appointment sync on Token `COMPLETED`**: Exact `Appointment` state synchronization when a linked `QueueToken` transitions `IN_SERVICE -> COMPLETED` remains an open design item awaiting explicit owner confirmation (historically depicted as `CHECKED_IN -> COMPLETED`).
2. **Appointment sync on Session Closure (`UNSERVED_CLINIC_CLOSED` / `NO_SHOW_UNRESPONSIVE`)**: Exact `Appointment` state synchronization when `QueueSession` closure resolves a linked `WAITING`, `CALLED`, or `SKIPPED` token to `CANCELLED` (`UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE`) remains an open design item awaiting explicit owner confirmation.

| Current State | Target State | Trigger / Event | Authorized Actor | Guard Conditions | Linked QueueToken Side Effect | Audit Event Recorded |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(None)* | **`BOOKED`** | Book Appointment | Patient, `ORG_ADMIN` | `Provider FOR SHARE`; `isActive = TRUE`; within effective availability & exceptions; no overlap (`uq_appointments_provider_time_exclusion`, `uq_appointments_patient_time_exclusion`). | None. Captures `serviceDurationMinutesSnapshot`. | `APPOINTMENT_BOOKED` |
| **`BOOKED`** | **`BOOKED`** | Reschedule Appointment | Patient, `ORG_ADMIN` | Current status is `BOOKED`; **same provider and same service only**; non-overlapping new slot (`[newStart, newEnd)`). | None. Updates `scheduledStartTime` / `scheduledEndTime` in place. | `APPOINTMENT_RESCHEDULED` |
| **`BOOKED`** | **`CHECKED_IN`** | Patient Check-in | Patient, `ORG_ADMIN`, Assigned `PROVIDER` | `scheduledStartTime - 15 min <= NOW() <= scheduledStartTime + 15 min`; Active `QueueSession` is `OPEN`. (Does not extend to end time). | Creates `QueueToken` in `WAITING` status (integer `tokenNumber`, derived `A-${tokenNumber}` display, `serviceDurationMinutesSnapshot` and `serviceNameSnapshot` copied). | `APPOINTMENT_CHECKED_IN` |
| **`BOOKED`** | **`CANCELLED`** | Advance Cancellation | Patient, `ORG_ADMIN` | Current status is `BOOKED`. | Slot freed (`uq_appointments_*_exclusion` no longer blocks). No token exists. | `APPOINTMENT_CANCELLED` |
| **`BOOKED`** | **`NO_SHOW`** | Pre-Check-in Forfeit | `ORG_ADMIN`, Assigned `PROVIDER` | `NOW() > Start + 15 min` without check-in. Accepts optional nullable `noShowReason`. | Slot forfeited. No token exists. | `APPOINTMENT_NO_SHOW` |
| **`CHECKED_IN`** | *(Open Item)* | Complete Consultation | Assigned `PROVIDER` | Active token transitions `IN_SERVICE -> COMPLETED`. | **[OPEN DESIGN ITEM - Pending Owner Approval]** Linked `Appointment` synchronization on `QueueToken -> COMPLETED`. | `TOKEN_COMPLETED` *(and appointment sync event TBD)* |
| **`CHECKED_IN`** | **`CANCELLED`** | Patient Leaves Waiting Room | Patient, `ORG_ADMIN`, Assigned `PROVIDER` | Active token in `WAITING`, `CALLED`, or `SKIPPED` transitions to `CANCELLED` (`PATIENT_DEPARTED`). | Synchronized atomically; sets reason `PATIENT_DEPARTED`. | `APPOINTMENT_CANCELLED` |
| **`CHECKED_IN`** | **`CANCELLED`** | Aborted Consultation | `ORG_ADMIN`, Assigned `PROVIDER` | Active token in consultation transitions `IN_SERVICE -> CANCELLED` (`POST /api/v1/queue-tokens/:tokenId/abort-consultation`). | Synchronized atomically; sets reason `CONSULTATION_ABORTED`. | `APPOINTMENT_CANCELLED` |
| **`CHECKED_IN`** | *(Open Item)* | Session Closure Resolution | `ORG_ADMIN`, Assigned `PROVIDER` | `QueueSession` closes with linked token in `WAITING`, `CALLED`, or `SKIPPED`. | **[OPEN DESIGN ITEM - Pending Owner Approval]** Linked `Appointment` synchronization for `UNSERVED_CLINIC_CLOSED` and `NO_SHOW_UNRESPONSIVE` closure resolutions. | `TOKEN_CANCELLED` *(and appointment sync event TBD)* |
| **`CHECKED_IN`** | **`NO_SHOW`** | Unresponsive Token Forfeit (Open Session) | `ORG_ADMIN`, Assigned `PROVIDER` | `QueueSession` is `OPEN`; `SKIPPED` token exceeds 30-min return window (`NOW() > skippedAt + 30 min`) via `POST /api/v1/queue-tokens/:tokenId/no-show`. | Synchronized atomically: Token becomes `CANCELLED` (`NO_SHOW_UNRESPONSIVE`), Appointment becomes `NO_SHOW`. | `APPOINTMENT_NO_SHOW` |
| **`CANCELLED`** | **`CHECKED_IN`** | Staff Reinstatement | `ORG_ADMIN`, Assigned `PROVIDER` | Same session still `OPEN`; `reinstatementCount < 2`; cancellation reason is `PATIENT_DEPARTED` only. | Synchronized atomically when token transitions `CANCELLED -> WAITING`. | `APPOINTMENT_REINSTATED` |

---

### 3.2 QueueSession Lifecycle Matrix

| Current State | Target State | Trigger / Action | Authorized Actor | Guard Conditions | Invariant & Side Effects | Audit Event Recorded |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(None)* | **`SCHEDULED`** | Schedule Shift | `ORG_ADMIN` | `Provider FOR SHARE`; `startTime < endTime`; no overlapping shift (`uq_provider_session_time_exclusion`); `overrideReason` required when outside effective recurring availability and applicable exceptions (not required when within valid availability). | Shift window reserved in GiST exclusion constraint (`tokenCounter = 0`). | `SESSION_SCHEDULED` |
| **`SCHEDULED`** | **`OPEN`** | Open Clinic Shift | `ORG_ADMIN`, Assigned `PROVIDER` | Session is `SCHEDULED`; current time permits shift opening. | Sets `openedAt = NOW()` (on first transition to `OPEN`). Check-ins, walk-ins, and calls enabled. | `SESSION_OPENED` |
| **`SCHEDULED`** | **`VOIDED`** | Void Mistaken Shift | `ORG_ADMIN` only | **`tokenCounter = 0`** (zero tokens ever created or served). | `VOIDED` is terminal. Vacates GiST exclusion window. Row retained. | `SESSION_VOIDED` |
| **`OPEN`** | **`PAUSED`** | Pause Queue | `ORG_ADMIN`, Assigned `PROVIDER` | Session is `OPEN`; **zero tokens `CALLED`** (`CALLED_TOKEN_PENDING`). Permitted while a token is `IN_SERVICE` (DR-12). | New `Call Next`, check-ins, and walk-ins suspended; ongoing `IN_SERVICE` consultations may finish while `PAUSED`; waiting tokens preserved. | `SESSION_PAUSED` |
| **`PAUSED`** | **`OPEN`** | Resume Queue | `ORG_ADMIN`, Assigned `PROVIDER` | Session is `PAUSED`. | `openedAt` remains unchanged (original opening timestamp). Operational queue actions restored. | `SESSION_RESUMED` |
| **`OPEN` / `PAUSED`** | **`CLOSED`** | Close Clinic Shift | `ORG_ADMIN`, Assigned `PROVIDER` | **No token is currently `IN_SERVICE`** (`ACTIVE_CONSULTATION_IN_PROGRESS`). | Sets `closedAt = NOW()`. All unresolved tokens deterministically resolved. Terminal state. | `SESSION_CLOSED` |

---

### 3.3 QueueToken Lifecycle Matrix

Tokens belong either to a scheduled appointment (`appointmentId != NULL`) or a walk-in (`appointmentId == NULL`). For guest walk-ins (`patientUserId == NULL`), a 256-bit tracking secret is hashed at rest (Prisma property `trackingTokenHash` mapped to PostgreSQL column `guest_tracking_secret_hash`) and permanently invalidated upon terminal states (`COMPLETED`, `CANCELLED`). Each token snapshots `serviceNameSnapshot` and `serviceDurationMinutesSnapshot` at creation and persists sequential integer `tokenNumber` from `QueueSession.tokenCounter` under `QueueSession FOR UPDATE` (displayed as `A-${tokenNumber}` or `W-${tokenNumber}`).

| Current State | Target State | Trigger / Action | Authorized Actor | Timing & Guard Conditions | Appointment-Linked Side Effect (`appointmentId != NULL`) | Walk-In Side Effect (`appointmentId == NULL`) | Audit Event Recorded |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(None)* | **`WAITING`** | Check-in / Walk-in | Patient (check-in), `ORG_ADMIN`, Assigned `PROVIDER` | `QueueSession` is `OPEN` (locked `FOR UPDATE`). Appointment: `Start - 15m <= NOW() <= Start + 15m`. Walk-in: `POST /api/v1/queue-sessions/:sessionId/walk-ins`. | Transitions linked `Appointment -> CHECKED_IN`. Increments `tokenCounter` and sets integer `tokenNumber` (`A-${tokenNumber}` display). | Issued standalone with integer `tokenNumber` (`W-${tokenNumber}` display), `serviceNameSnapshot`, `serviceDurationMinutesSnapshot`. Guest receives plaintext tracking secret once. | `TOKEN_CREATED` |
| **`WAITING`** | **`CALLED`** | Call Next | `ORG_ADMIN`, Assigned `PROVIDER` | Session `OPEN` (locked `FOR UPDATE`); **No token `CALLED` or `IN_SERVICE`** (`single_active_call_per_session`). Ordering: `priority_next DESC, recalled_at ASC NULLS LAST, queue_order_time ASC, created_at ASC, id ASC`. | Priority consumed (`priorityNext = FALSE`). `calledAt = NOW()`. Enforces single active call. | Same token state change. | `TOKEN_CALLED` |
| **`WAITING`** | **`CANCELLED`** | Leave Queue | Patient (own token), `ORG_ADMIN`, Assigned `PROVIDER` | Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE`. Session `OPEN` or `PAUSED`; token `WAITING`. | `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Synchronizes `Appointment -> CANCELLED`. | `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`CALLED`** | **`IN_SERVICE`** | Start Service | Assigned `PROVIDER` | Acquires `QueueSession FOR SHARE -> QueueToken FOR UPDATE`. Session `OPEN`; token `CALLED`; **`NOW() < calledAt + 5 min`** (`CALLED_RESPONSE_WINDOW_EXPIRED`). | Sets `serviceStartedAt = NOW()`. Active call slot remains occupied. | Same token state change. | `TOKEN_SERVICE_STARTED` |
| **`CALLED`** | **`SKIPPED`** | Skip Patient | `ORG_ADMIN`, Assigned `PROVIDER` | Locks `QueueToken FOR UPDATE`. Session `OPEN`; token `CALLED`; **`NOW() >= calledAt + 5 min`**. | `skippedAt = NOW()`. Vacates active call slot. Linked appointment remains `CHECKED_IN`. | `skippedAt = NOW()`. Vacates active call slot. | `TOKEN_SKIPPED` |
| **`CALLED`** | **`CANCELLED`** | Cancel Called Token | Patient (own token), `ORG_ADMIN`, Assigned `PROVIDER` | Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE`. Session `OPEN`; token `CALLED`. | `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Vacates call slot. `Appointment -> CANCELLED`. | `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Vacates call slot. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`IN_SERVICE`** | **`COMPLETED`** | Complete Service | Assigned `PROVIDER` | Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE`. Session `OPEN` or `PAUSED` (DR-12); token `IN_SERVICE`. | Sets `completedAt = NOW()`. Vacates active call slot. **[OPEN DESIGN ITEM - Pending Owner Approval]** Linked `Appointment` sync behavior. | Sets `completedAt = NOW()`. Vacates active call slot. Revokes guest secret. | `TOKEN_COMPLETED` |
| **`IN_SERVICE`** | **`CANCELLED`** | Abort Consultation | `ORG_ADMIN`, Assigned `PROVIDER` | Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE`. Session `OPEN` or `PAUSED`; token `IN_SERVICE` (`POST /api/v1/queue-tokens/:tokenId/abort-consultation`). | Sets `cancelledAt = NOW()`, reason `CONSULTATION_ABORTED`. Vacates call slot. `Appointment -> CANCELLED`. | Sets `cancelledAt = NOW()`, reason `CONSULTATION_ABORTED`. Vacates call slot. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`SKIPPED`** | **`WAITING`** | Recall Skipped | `ORG_ADMIN`, Assigned `PROVIDER` | Locks `QueueSession FOR UPDATE -> QueueToken FOR UPDATE`. `recallCount < 1`; session `OPEN`; **`NOW() <= skippedAt + 30 min`** (inclusive). | Sets `priorityNext = TRUE`, `recallCount = 1`, `recalledAt = NOW()`. Linked appointment remains `CHECKED_IN`. | Same token state change. | `TOKEN_RECALLED` |
| **`SKIPPED`** | **`CANCELLED`** | Voluntary Departure | Patient (own token), `ORG_ADMIN`, Assigned `PROVIDER` | Locks `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE`. Session `OPEN` or `PAUSED`; token `SKIPPED` (before session close). | Sets `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Synchronizes `Appointment -> CANCELLED`. | Sets `cancelledAt = NOW()`, reason `PATIENT_DEPARTED`. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`SKIPPED`** | **`CANCELLED`** | Return Window Expired | `ORG_ADMIN`, Assigned `PROVIDER` | Locks `QueueSession FOR SHARE -> Appointment FOR UPDATE` (if linked) `-> QueueToken FOR UPDATE` (held until commit). Session `OPEN`; token `SKIPPED`; **`NOW() > skippedAt + 30 min`** (`POST /api/v1/queue-tokens/:tokenId/no-show`). | Sets `cancelledAt = NOW()`, reason `NO_SHOW_UNRESPONSIVE`. Synchronizes `Appointment -> NO_SHOW`. | Sets `cancelledAt = NOW()`, reason `NO_SHOW_UNRESPONSIVE`. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`SKIPPED`** | **`CANCELLED`** | Session Closure Resolution | `ORG_ADMIN`, Assigned `PROVIDER` | Session closing with `NOW() <= skippedAt + 30 min`. | Sets `cancelledAt = NOW()`, reason `UNSERVED_CLINIC_CLOSED`. **[OPEN DESIGN ITEM - Pending Owner Approval]** Linked `Appointment` sync behavior. | Sets `cancelledAt = NOW()`, reason `UNSERVED_CLINIC_CLOSED`. Revokes guest secret. | `TOKEN_CANCELLED` |
| **`CANCELLED`** | **`WAITING`** | Staff Reinstatement | `ORG_ADMIN`, Assigned `PROVIDER` | Same session still `OPEN`; **`reinstatementCount < 2`**; cancellation reason is `PATIENT_DEPARTED` only. | Sets `reinstatedAt = NOW()`, `reinstatementCount += 1`, `queueOrderTime = NOW()`. Synchronizes `Appointment -> CHECKED_IN`. | Sets `reinstatedAt = NOW()`, `reinstatementCount += 1`, `queueOrderTime = NOW()`. Issues fresh guest secret if guest. | `TOKEN_REINSTATED` |

---

## 4. Session-Closure Resolution Matrix

Session closure is authorized by `ORG_ADMIN` or the assigned `PROVIDER` (`POST /api/v1/queue-sessions/:id/close`), and is **blocked** (`409 Conflict`, `ACTIVE_CONSULTATION_IN_PROGRESS`) if any token is currently `IN_SERVICE`. Upon closure, the system deterministically resolves all remaining unresolved active tokens (`WAITING`, `CALLED`, `SKIPPED`) in a single transaction while holding `QueueSession FOR UPDATE`, strictly according to the matrix below (staff cannot arbitrarily choose a no-show outcome).

Voluntary departures (`PATIENT_DEPARTED`) are recorded during open sessions via token leave/cancellation endpoints; if a patient departed prior to closure, their token is already in `CANCELLED` status (`PATIENT_DEPARTED`). Thus, at session closure, all tokens remaining in `WAITING` were unserved patients waiting for care and deterministically resolve to `CANCELLED` with resolution reason `UNSERVED_CLINIC_CLOSED`.

**Explicitly Open Design Item (Pending Owner Approval):** Exact `Appointment.status` synchronization when `QueueSession` closure resolves an appointment-linked token (`WAITING`, `CALLED`, or `SKIPPED`) to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE` remains open for owner confirmation and must not be finalized silently.

| Token State at Closure | Permitted Resolution Reason | Resulting Token Status | Linked Appointment Behavior | Walk-In Behavior (No Appointment) | Timing & Clinical Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`WAITING`** | `UNSERVED_CLINIC_CLOSED` | `CANCELLED` | **[OPEN DESIGN ITEM]** Pending owner confirmation for linked appointment sync on `UNSERVED_CLINIC_CLOSED`. | `CANCELLED` *(Reason: UNSERVED_CLINIC_CLOSED)* | Clinic shift ended before patient could be seen. Patient is not penalized. |
| **`WAITING`** | `NO_SHOW_UNRESPONSIVE` | **FORBIDDEN** | **FORBIDDEN** | **FORBIDDEN** | **A waiting patient who was never called cannot be marked a no-show.** API rejects with `400 Bad Request`. |
| **`CALLED`** | `NO_SHOW_UNRESPONSIVE` | `CANCELLED` | **[OPEN DESIGN ITEM]** Pending owner confirmation for linked appointment sync on `NO_SHOW_UNRESPONSIVE` closure. | `CANCELLED` *(Reason: NO_SHOW_UNRESPONSIVE)* | Permitted **only if `NOW() >= calledAt + 5 min`** before closure. |
| **`CALLED`** | `UNSERVED_CLINIC_CLOSED` | `CANCELLED` | **[OPEN DESIGN ITEM]** Pending owner confirmation for linked appointment sync on `UNSERVED_CLINIC_CLOSED`. | `CANCELLED` *(Reason: UNSERVED_CLINIC_CLOSED)* | Mandatory default if clinic closed while 5-minute response window was still active (`NOW() < calledAt + 5 min`). |
| **`SKIPPED`** | `NO_SHOW_UNRESPONSIVE` | `CANCELLED` | **[OPEN DESIGN ITEM]** Pending owner confirmation for linked appointment sync on `NO_SHOW_UNRESPONSIVE` closure. | `CANCELLED` *(Reason: NO_SHOW_UNRESPONSIVE)* | Permitted **only if `NOW() > skippedAt + 30 min`** before closure. |
| **`SKIPPED`** | `UNSERVED_CLINIC_CLOSED` | `CANCELLED` | **[OPEN DESIGN ITEM]** Pending owner confirmation for linked appointment sync on `UNSERVED_CLINIC_CLOSED`. | `CANCELLED` *(Reason: UNSERVED_CLINIC_CLOSED)* | **Mandatory default if session closes while 30-min window is still active (`NOW() <= skippedAt + 30 min`)**. |

---

## 5. Dynamic Wait-Time Estimation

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

---

## 6. Reinstatement Eligibility Matrix

Reinstatement is a recovery action permitting authorized staff (`ORG_ADMIN` or the assigned `PROVIDER`) to restore an eligible cancelled token to `WAITING` status at the **tail of the ordinary queue** (`queue_order_time = NOW()`), preserving the immutable original arrival time in `checkInTime`.

Only **`PATIENT_DEPARTED`** cancellations are eligible for reinstatement (`reinstatementCount < 2` while the same `QueueSession` remains `OPEN`). Note: `ACCIDENTAL_CANCELLATION` is removed from Phase 1 and is **not** a distinct cancellation or reinstatement reason; accidental staff cancellations use `PATIENT_DEPARTED` only when applicable under audit logging.

| Cancellation Reason / Origin | Reinstatement Eligible? | Authorized Actor | Required Pre-conditions & Guards | Resulting Token & Appointment States | Audit Event Recorded |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`PATIENT_DEPARTED`** (Voluntary Departure) | **Eligible** | `ORG_ADMIN`, Assigned `PROVIDER` | Same `QueueSession` is `OPEN`; Token is `CANCELLED`; `reinstatementCount < 2`. | Token: `WAITING` (queue tail, `queueOrderTime = NOW()`). Linked Appointment: `CHECKED_IN`. Issues fresh guest tracking secret if guest walk-in. | `TOKEN_REINSTATED`, `APPOINTMENT_REINSTATED` |
| **`NO_SHOW_UNRESPONSIVE`** (Missed call or expired return window) | **Ineligible** | N/A | Patient failed to respond within 5-min call window or 30-min skipped return window. | Blocked (`400 Bad Request`, `NO_SHOW_INELIGIBLE_FOR_REINSTATEMENT`). | None |
| **`CONSULTATION_ABORTED`** (Mid-service abort/emergency) | **Ineligible** | N/A | Clinical/safety abort during `IN_SERVICE`. Re-entry requires new clinical booking/check-in. | Blocked (`400 Bad Request`, `ABORTED_CONSULTATION_INELIGIBLE`). | None |
| **`UNSERVED_CLINIC_CLOSED`** (Clinic shift ended) | **Ineligible** | N/A | Session is `CLOSED`. Cannot reinstate into a non-open session. | Blocked (`400 Bad Request`, `SESSION_NOT_OPEN`). | None |
| **`ADVANCE_CANCELLATION`** (Cancelled before check-in) | **Ineligible** | N/A | No `QueueToken` exists (`Appointment.status = BOOKED` -> `CANCELLED`). | Blocked (`400 Bad Request`, `NO_TOKEN_TO_REINSTATE`). | None |

---

## 7. Concurrency, Locking & Isolation Protocol

QueueLess protects invariants using explicit PostgreSQL row-level locking (`FOR UPDATE` / `FOR SHARE`), database exclusion/unique constraints, and targeted isolation levels (`READ COMMITTED` by default rather than blanket `Serializable` across all transactions).

1. **Global Lock Acquisition Hierarchy**:
   - Always acquire locks in order: `Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken`.
   - When acquiring multiple rows of the same entity (e.g., `Appointment` or `QueueToken`), always acquire locks in deterministic primary-key order (`ORDER BY id ASC`).
2. **Provider Coordination Lock (`FOR SHARE` vs `FOR UPDATE`)**:
   - **Booking (`Appointment`), Rescheduling, and Session Creation (`QueueSession`)**: Acquire `SELECT id, is_active FROM providers WHERE id = :providerId FOR SHARE`, validate `is_active = TRUE`, and verify effective schedule/exceptions. PostgreSQL GiST exclusion constraints (`uq_appointments_provider_time_exclusion`, `uq_appointments_patient_time_exclusion`, `uq_provider_session_time_exclusion`) enforce interval non-overlap atomically without `Serializable`.
   - **Availability & Exception Mutation (DR-08)**: Creating, updating, or deleting `ProviderAvailability` or `ProviderAvailabilityException` (`type = FULL_DAY_CLOSED | CUSTOM_HOURS`) acquires `SELECT id, is_active FROM providers WHERE id = :providerId FOR UPDATE`, checks all active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule, and rejects conflicting mutations with HTTP `409 Conflict` (affected appointments must be explicitly resolved via authorized cancellation or rescheduling first). Never silently cancels, moves, reassigns, or invalidates existing appointments, and never silently modifies existing `QueueSession` records.
   - **Provider Deactivation**: Acquires `SELECT id, is_active FROM providers WHERE id = :providerId FOR UPDATE`, blocking concurrent booking or session creation. Rejects deactivation if any `SCHEDULED`, `OPEN`, or `PAUSED` `QueueSession` exists, or if any unresolved `CHECKED_IN` appointment (even without a `QueueSession` or past `scheduledEndTime`), future `BOOKED` appointment, or `BOOKED` appointment still within its inclusive check-in window (including 15-minute grace) exists. Does not silently cancel, reassign, or move appointments; existing appointments must be resolved via authorized workflows first.
3. **Check-In, Walk-In & Sequential `tokenNumber` Allocation**:
   - Acquires `SELECT id, status, token_counter FROM queue_sessions WHERE id = :sessionId FOR UPDATE` first, and for appointment check-in subsequently acquires `SELECT id, status FROM appointments WHERE id = :appointmentId FOR UPDATE`, strictly conforming to `QueueSession -> Appointment -> QueueToken`.
   - Validates `session.status === 'OPEN'`, atomically increments `tokenCounter` via `UPDATE ... RETURNING`, assigns the returned integer to `QueueToken.tokenNumber` (`INT`), inserts `QueueToken`, and (`appointmentId != NULL`) transitions `Appointment -> CHECKED_IN`. Display strings are derived at the API/presentation layer (`A-${tokenNumber}` for appointment-linked tokens, `W-${tokenNumber}` for walk-in tokens). Failed transactions roll back uncommitted increments atomically; committed numbers are never reused, `MAX(tokenNumber) + 1` is never used, and `@@unique([queueSessionId, tokenNumber])` and `@unique(map: "uq_queue_tokens_appointment_id")` backstop invariants at commit.
4. **Call Next Protocol**:
   - Acquires `QueueSession FOR UPDATE`, verifies `session.status === 'OPEN'` and no existing token in `('CALLED', 'IN_SERVICE')`.
   - Selects the next candidate ordered by `priority_next DESC, recalled_at ASC NULLS LAST, queue_order_time ASC, created_at ASC, id ASC` using `FOR UPDATE SKIP LOCKED`, consumes `priorityNext = FALSE`, sets `status = 'CALLED'`, `calledAt = NOW()`. `single_active_call_per_session` prevents double active calls.
5. **Start Service Protocol (`QueueSession FOR SHARE -> QueueToken FOR UPDATE`)**:
   - Invoked by the assigned `PROVIDER` (`POST /api/v1/queue-tokens/:tokenId/start-service`) to transition a `CALLED` token to `IN_SERVICE`.
   - **Lock Sequence**: First acquires `SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR SHARE`, then acquires `SELECT id, status, called_at FROM queue_tokens WHERE id = :tokenId FOR UPDATE`.
   - **Mandatory Post-Lock Revalidation & Guard Precedence**:
     1. Reject if `QueueSession.status === 'CLOSED'` (`409 Conflict`, `QUEUE_SESSION_CLOSED`) or `PAUSED` (`409 Conflict`, `QUEUE_SESSION_PAUSED`).
     2. Reject if `token.status !== 'CALLED'` (`409 Conflict`, `TOKEN_NOT_CALLED`).
     3. Reject if `NOW() >= token.calledAt + INTERVAL '5 minutes'` (`409 Conflict`, `CALLED_RESPONSE_WINDOW_EXPIRED`). Providers cannot start service on an expired `CALLED` token; it must be skipped or resolved.
     4. Otherwise set `token.status = 'IN_SERVICE'`, `service_started_at = NOW()`.
   - **Mutual Exclusion with Pause & Session Closure**:
     Because `Pause` and `Session Closure` acquire `QueueSession FOR UPDATE` while `Start Service` acquires `QueueSession FOR SHARE`:
     - If `Start Service` obtains `QueueSession FOR SHARE` first and transitions the `CALLED` token to `IN_SERVICE`, a waiting `Pause` subsequently succeeds (`OPEN -> PAUSED`, allowing the ongoing consultation to finish while `PAUSED`), whereas a waiting `Close` inspects locked token states and aborts with `409 Conflict` (`ACTIVE_CONSULTATION_IN_PROGRESS`).
     - If `Pause` or `Close` obtains `QueueSession FOR UPDATE` first, `Start Service` blocks until `Pause`/`Close` commits; upon acquiring `QueueSession FOR SHARE`, `Start Service` immediately detects `PAUSED` or `CLOSED` (and changed token state) and aborts cleanly with `409 Conflict`.
     - **Hierarchy Conformance**: `QueueSession -> QueueToken` strictly obeys the global lock hierarchy without lock-order inversion.
6. **Pause & Resume Protocol (DR-12)**:
   - Acquires `QueueSession FOR UPDATE`.
   - **Pause (`OPEN -> PAUSED`)**: Verifies `status === 'OPEN'` and verifies zero `CALLED` tokens (`409 Conflict`, `CALLED_TOKEN_PENDING`). Pause is permitted while a token is `IN_SERVICE` (ongoing consultations may finish while the session remains `PAUSED`). Transitions to `PAUSED`.
   - **Resume (`PAUSED -> OPEN`)**: Verifies `status === 'PAUSED'`, transitions to `OPEN` without modifying `openedAt`.
7. **Reinstatement Protocol**:
   - Step 1: Acquires `SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR UPDATE`.
   - Step 2: Verifies `status === 'OPEN'` after lock acquisition (`QUEUE_SESSION_NOT_OPEN`).
   - Step 3: If appointment-linked, acquires `SELECT id, status FROM appointments WHERE id = :appointmentId FOR UPDATE`.
   - Step 4: Acquires `SELECT * FROM queue_tokens WHERE id = :tokenId FOR UPDATE`.
   - Step 5: Validates `status === 'CANCELLED'`, `reinstatementCount < 2`, and reason `PATIENT_DEPARTED` only.
   - Step 6: Sets `status = 'WAITING'`, `queue_order_time = NOW()`, `reinstated_at = NOW()`, `reinstatementCount += 1`, synchronizes `Appointment -> CHECKED_IN`, and generates a fresh guest tracking secret if `patientUserId == NULL`.
8. **Session Closure Protocol**:
   - Authorized by `ORG_ADMIN` or assigned `PROVIDER` (`POST /api/v1/queue-sessions/:id/close`).
   - Executes in global hierarchy order (`QueueSession -> Appointment -> QueueToken`):
     1. Acquire `SELECT id, status FROM queue_sessions WHERE id = :sessionId FOR UPDATE`.
     2. Verify `status IN ('OPEN', 'PAUSED')`. If already `CLOSED`, return idempotent success; if `VOIDED`, return `409`. Verify zero tokens are `IN_SERVICE` (`409 Conflict`, `ACTIVE_CONSULTATION_IN_PROGRESS`).
     3. Inspect affected unresolved tokens (`status IN ('WAITING', 'CALLED', 'SKIPPED')`) and distinct non-null `appointment_id` values.
     4. Lock linked appointments in deterministic order (`ORDER BY id ASC FOR UPDATE`).
     5. Lock affected tokens in deterministic order (`ORDER BY id ASC FOR UPDATE`).
     6. **Post-Lock Revalidation**: Re-verify zero affected tokens are `IN_SERVICE`; abort with `409 Conflict` (`ACTIVE_CONSULTATION_IN_PROGRESS`) if any active consultation exists.
     7. **Deterministic Token Resolution**: Resolve `WAITING` -> `UNSERVED_CLINIC_CLOSED`; `CALLED` -> `NO_SHOW_UNRESPONSIVE` if `NOW() >= calledAt + 5m` else `UNSERVED_CLINIC_CLOSED`; `SKIPPED` -> `NO_SHOW_UNRESPONSIVE` if `NOW() > skippedAt + 30m` else `UNSERVED_CLINIC_CLOSED`. Revoke any walk-in guest secrets. Linked `Appointment` synchronization behavior on closure remains an open design item pending owner approval.
     8. Set `QueueSession.status = 'CLOSED'`, `closed_at = NOW()`, and commit atomically.
9. **Refresh Token Rotation & Reuse Detection Protocol**:
   - Runs under `READ COMMITTED` with `SELECT ... FOR UPDATE` on `refresh_tokens` inside a single database transaction:
     1. Validates Origin/Referer and synchronizer CSRF token (`X-CSRF-Token` against stored `csrf_token_hash`). Invalid or missing CSRF returns `403` **without** revoking the refresh token family.
     2. Acquires `SELECT * FROM refresh_tokens WHERE token_hash = :hash FOR UPDATE` and re-reads/validates state after lock acquisition.
     3. If `revoked_at IS NOT NULL` OR `used_at IS NOT NULL`: treats as refresh-token reuse / theft, revokes **all active tokens in the same `family_id`**, clears cookies, commits the revocation, and returns `401 Unauthorized`.
     4. If expired (`expires_at <= NOW()`): marks expired/revoked if needed, clears cookies, and returns `401 Unauthorized`.
     5. Valid unused token: atomically marks `used_at = NOW()`, sets `replaced_by_token_id` to the newly inserted successor in the same `family_id`, binds a fresh CSRF token hash, commits, sets the rotated cookies, and issues a new 15-minute access JWT.
10. **Per-Operation Isolation & Locking Matrix**:
   `Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken`

   | Operation | Isolation Level | Permitted `QueueSession` States | `QueueSession` Lock? | Lock Acquisition Sequence | Concurrency, Post-Lock Revalidation & Safety Rationale |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | **Appointment Booking** | `READ COMMITTED` | N/A | No | `Provider FOR SHARE` | `is_active = TRUE` check + GiST exclusion constraints (`uq_appointments_provider_time_exclusion`, `uq_appointments_patient_time_exclusion`). |
   | **Appointment Rescheduling** | `READ COMMITTED` | N/A | No | `Provider FOR SHARE` -> `Appointment FOR UPDATE` | Enforces `BOOKED` status + same provider/service + GiST exclusion constraints on updated interval. |
   | **Availability / Exception Mutation** | `READ COMMITTED` | Any (never silently altered) | No | `Provider FOR UPDATE` -> target schedule rows `FOR UPDATE` | Checks active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule; rejects conflicts with `409 Conflict`; never silently cancels/moves/reassigns appointments or silently modifies `QueueSession` records. |
   | **Provider Deactivation** | `READ COMMITTED` | Blocks `SCHEDULED`/`OPEN`/`PAUSED` | No | `Provider FOR UPDATE` | Blocks concurrent booking/session creation (`Provider FOR SHARE`) and enforces active session, unresolved `CHECKED_IN`, future `BOOKED`, and active check-in-grace `BOOKED` blockers. |
   | **Appointment Check-In** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `Appointment FOR UPDATE` | Revalidates `OPEN` under lock; atomically increments `tokenCounter` for integer `tokenNumber` (`A-${tokenNumber}` display; rolls back on abort), enforces inclusive `[Start - 15m, Start + 15m]`, and prevents duplicate token via `@unique(map: "uq_queue_tokens_appointment_id")`. |
   | **Walk-In Join** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` | Revalidates `status === 'OPEN'`, increments `tokenCounter`, allocates integer `tokenNumber` (`W-${tokenNumber}` display), returns plaintext 256-bit guest secret once. |
   | **Call Next** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `QueueToken FOR UPDATE SKIP LOCKED` | Serializes against `Pause`/`Close`; revalidates `OPEN` and single active call (`single_active_call_per_session`). |
   | **Start Service** | `READ COMMITTED` | `OPEN` only | Yes (`FOR SHARE`) | `QueueSession FOR SHARE` -> `QueueToken FOR UPDATE` | Blocks against `Pause`/`Close`; revalidates `OPEN`, `CALLED`, and `NOW() < calledAt + 5m`. |
   | **Pause / Resume Session** | `READ COMMITTED` | `OPEN` (`Pause`), `PAUSED` (`Resume`) | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` | `Pause` rejects only if any `CALLED` token exists (`CALLED_TOKEN_PENDING`); allowed while `IN_SERVICE` (ongoing consultation finishes while `PAUSED`). |
   | **Skip Patient** | `READ COMMITTED` | `OPEN` only | No | `QueueToken FOR UPDATE` | Safe without session lock: `Pause` is barred by `CALLED_TOKEN_PENDING`, and `Session Closure` locks unresolved `QueueToken` rows `FOR UPDATE`. Revalidates `token.status === 'CALLED'`, `NOW() >= calledAt + 5m`, and `QueueSession.status === 'OPEN'` after lock (if Closure committed first, token is `CANCELLED` and Skip aborts with `409`). |
   | **QueueToken No-Show (`SKIPPED`)** | `READ COMMITTED` | `OPEN` only | Yes (`FOR SHARE`, held until commit) | `QueueSession FOR SHARE -> Appointment FOR UPDATE` (if linked) `-> QueueToken FOR UPDATE` | Holding `QueueSession FOR SHARE` until commit prevents concurrent `Pause` or `Session Closure` (`QueueSession FOR UPDATE`) from changing the session state mid-operation while preserving appointment-before-token order. Revalidates `QueueSession.status === 'OPEN'`, `token.status === 'SKIPPED'`, and `NOW() > skippedAt + 30m` after acquiring the locks. |
   | **Complete Service** | `READ COMMITTED` | `OPEN` or `PAUSED` | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Safe without session lock: `Session Closure` rejects whenever any `IN_SERVICE` token exists (`409`), and DR-12 `Pause` permits `IN_SERVICE` consultations to finish. Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')` after lock. |
   | **Abort Consultation** | `READ COMMITTED` | `OPEN` or `PAUSED` | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Safe without session lock (`Closure` blocks on `IN_SERVICE`; `Pause` allows `IN_SERVICE` finish). Revalidates `token.status === 'IN_SERVICE'` and `QueueSession.status IN ('OPEN', 'PAUSED')` under lock; synchronizes `Appointment -> CANCELLED` (`CONSULTATION_ABORTED`). |
   | **Patient Departure / Token Cancellation** | `READ COMMITTED` | `OPEN` or `PAUSED` (`WAITING`/`SKIPPED`); `OPEN` (`CALLED`) | No | `Appointment FOR UPDATE` (if linked) -> `QueueToken FOR UPDATE` | Same `Appointment -> QueueToken` order prevents deadlock vs Closure. Safe without session lock: Closure must lock the token `FOR UPDATE` before resolving/closing. Revalidates `token.status IN ('WAITING', 'CALLED', 'SKIPPED')` and `QueueSession.status IN ('OPEN', 'PAUSED')` under lock; sets `PATIENT_DEPARTED`. |
   | **Recall Patient** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `QueueToken FOR UPDATE` | Serializes against `Pause`/`Close`; revalidates `OPEN`, `token.status === 'SKIPPED'`, `recallCount < 1`, and `NOW() <= skippedAt + 30m`. |
   | **Reinstatement** | `READ COMMITTED` | `OPEN` only | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `Appointment FOR UPDATE` -> `QueueToken FOR UPDATE` | Serializes against `Pause`/`Close`; revalidates `OPEN`, `token.status === 'CANCELLED'`, `reinstatementCount < 2`, and `PATIENT_DEPARTED` only. |
   | **Session Closure** | `READ COMMITTED` | `OPEN` or `PAUSED` | Yes (`FOR UPDATE`) | `QueueSession FOR UPDATE` -> `Appointment FOR UPDATE` -> `QueueToken FOR UPDATE` | Serializes against `Start Service` (`FOR SHARE`) and `Pause` (`FOR UPDATE`); pre- and post-lock check blocks if `IN_SERVICE` (`409`); deterministically resolves unresolved tokens and sets `closedAt = NOW()`. |
   | **Refresh Token Rotation** | `READ COMMITTED` | N/A | No | `RefreshToken FOR UPDATE` | Atomic reuse detection and family revocation after CSRF verification. |

   **Deadlock Avoidance in Queue Lifecycle Paths**: The analyzed queue and booking paths follow the documented lock acquisition hierarchy and deterministic primary-key ordering (`ORDER BY id ASC`), subject to the stated transaction assumptions. This is not a formal proof of application-wide deadlock freedom.