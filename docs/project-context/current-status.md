# QueueLess - Current Status

- **Last updated:** 2026-11-27
- **Baseline commit:** `e74298b38464bbc77ceb334d3ecdea1ef8cdbc4a` (`master`)
- **Current phase:** Phase 0 - Approved & Documentation Reconciled (Phase 1 Not Started)
- **Status:** Phase 0 baseline approved on 2026-11-04 and documentation-only reconciled on 2026-11-27 across all canonical specs and ADRs. Phase 1 implementation is not started and awaits explicit project-owner authorization (plus resolution of two explicitly open Appointment synchronization items).

## Verified facts

- The project constitution is preserved in `AGENTS.md` and reconciled with owner-approved decisions DR-01 through DR-14 and 2026-11-27 clarifications.
- Repository hygiene files (`.gitignore`, `LICENSE`, `SECURITY.md`) are present and untouched; `Report/` and `*.diff` excluded in `.gitignore`.
- All Markdown files verified as valid pure-ASCII UTF-8 without BOM or mojibake strings on disk.
- Owner-approved Appointment & Availability rules reconciled:
  - Inclusive check-in window at both boundaries (`scheduledStartTime - 15 minutes <= NOW() <= scheduledStartTime + 15 minutes`, `APPOINTMENT_CHECKIN_GRACE_MINUTES = 15`); does not extend to `scheduledEndTime`. Pre-check-in forfeit (`POST /api/v1/appointments/:appointmentId/no-show`, permitted only when `NOW() > scheduledStartTime + 15 minutes`) accepts optional nullable `noShowReason`.
  - Appointment captures `serviceDurationMinutesSnapshot`; same-provider/same-service rescheduling permitted while `BOOKED` (`POST /api/v1/appointments/:appointmentId/reschedule`).
  - PostgreSQL GiST exclusion constraints `uq_appointments_provider_time_exclusion` and `uq_appointments_patient_time_exclusion` (`WHERE (status IN ('BOOKED', 'CHECKED_IN'))` -> `409 Conflict` `PROVIDER_APPOINTMENT_OVERLAP` / `PATIENT_APPOINTMENT_OVERLAP`).
  - Recurring `ProviderAvailability` (`effectiveStartDate` mandatory, `effectiveEndDate` nullable, non-overlapping ranges) plus date-level `ProviderAvailabilityException` (`@@unique([providerId, locationId, exceptionDate])`; `type` enum `FULL_DAY_CLOSED` with zero child intervals, or `CUSTOM_HOURS` with one or more `ProviderAvailabilityExceptionInterval` child rows replacing recurring availability for that date; `reason` optional & staff-only, omitted from public slot queries). Creating, updating, or deleting availability or exceptions acquires `Provider FOR UPDATE`, checks active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule, rejects conflicts with HTTP `409 Conflict` without silently altering appointments or existing `QueueSession` records.
  - Provider onboarding links to a single `Location` (`Provider.locationId`, `ON DELETE RESTRICT`) and allows creating a new `User` or linking an existing verified `User`.
- Skipped-token return window boundary standardized: recall allowed through `NOW() <= skippedAt + 30 minutes`; `NO_SHOW_UNRESPONSIVE` (`POST /api/v1/queue-tokens/:tokenId/no-show`) permitted only when `NOW() > skippedAt + 30 minutes` while session is `OPEN`; defaults to `UNSERVED_CLINIC_CLOSED` if session closes while `NOW() <= skippedAt + 30 minutes`.
- Concurrency, API, and Security designs reconciled:
  - Global lock acquisition hierarchy: `Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken` (`ORDER BY id ASC` within an entity). Default isolation `READ COMMITTED` with explicit row locks rather than blanket `Serializable`.
  - `Provider FOR UPDATE` coordinates deactivation, rejecting deactivation if any `SCHEDULED`/`OPEN`/`PAUSED` session, any unresolved `CHECKED_IN` appointment, any future `BOOKED` appointment, or any `BOOKED` appointment within its inclusive check-in window (including 15-minute grace) exists; appointments must be resolved via authorized workflows rather than silently cancelled/moved. Serializes against `Provider FOR SHARE` booking, rescheduling, and session creation.
  - `Start Service` acquires `QueueSession FOR SHARE -> QueueToken FOR UPDATE` (mutual exclusion with `Pause` and `Session Closure` in strict hierarchy order) and requires `NOW() < calledAt + 5 minutes` (`CALLED_RESPONSE_WINDOW_EXPIRED`).
  - `QueueToken No-Show` (`POST /api/v1/queue-tokens/:tokenId/no-show`, `SKIPPED -> CANCELLED` when `NOW() > skippedAt + 30 minutes`) acquires `QueueSession FOR SHARE -> Appointment FOR UPDATE (if linked) -> QueueToken FOR UPDATE` and holds `QueueSession FOR SHARE` until commit so concurrent `Pause` or `Session Closure` cannot change session state mid-operation.
  - `Pause` (DR-12) acquires `QueueSession FOR UPDATE`: permitted while `IN_SERVICE` (ongoing consultation finishes while `PAUSED`) and rejected only when any token is `CALLED` (`409 Conflict`, `CALLED_TOKEN_PENDING`).
  - Check-in (`QueueSession FOR UPDATE -> Appointment FOR UPDATE`) and Walk-in (`QueueSession FOR UPDATE`, `POST /api/v1/queue-sessions/:sessionId/walk-ins`) allocate sequential integer `QueueToken.tokenNumber` from `QueueSession.tokenCounter` (rolled back on transaction abort; committed numbers never reused; derived display prefixes `A-${tokenNumber}` / `W-${tokenNumber}`). QueueTokens capture `serviceNameSnapshot`, `serviceDurationMinutesSnapshot`, optional `patientUserId` (`patient_user_id`), and `@unique(map: "uq_queue_tokens_appointment_id")` (`APPOINTMENT_ALREADY_HAS_QUEUE_TOKEN`).
  - Dynamic wait-time estimation uses `serviceDurationMinutesSnapshot` and tie-breakers `createdAt ASC, id ASC`.
  - Reinstatement permitted at most twice (`reinstatementCount < 2`) while `OPEN`, restricted to `ORG_ADMIN` or assigned `PROVIDER`, and eligible strictly for `PATIENT_DEPARTED` (`ACCIDENTAL_CANCELLATION` removed).
  - Session closure sets `closedAt` and blocks while `IN_SERVICE` (`409` `ACTIVE_CONSULTATION_IN_PROGRESS`); first `SCHEDULED -> OPEN` sets `openedAt`; `VOIDED` allowed strictly when `tokenCounter === 0` (`ORG_ADMIN` only); `uq_provider_session_time_exclusion` (`PROVIDER_QUEUE_SESSION_OVERLAP`) enforces non-overlap, with `overrideReason` required when outside effective weekly availability and applicable date exceptions.
  - Guest walk-ins track via `GET /api/v1/public/queue-tracking` (`X-Queue-Tracking-Token`, Prisma `trackingTokenHash` mapped to PostgreSQL `guest_tracking_secret_hash`); registered patients track via `GET /api/v1/queue-tokens/:tokenId/tracking`.
  - ADR-004 Option 1 includes `SameSite=Lax`, synchronizer `X-CSRF-Token` + `csrfTokenHash`, `POST /api/v1/auth/csrf/bootstrap`, atomic `RefreshToken FOR UPDATE` rotation + reuse family revocation (invalid CSRF rejects with `403` without revoking families), cookie-only `/logout`, 15-min `PasswordResetToken` revoking all active user refresh families on password reset, and Phase 1 rate limiting.
  - Standard error envelope `{ "error": { "code", "message" } }` (not RFC 7807) with Prisma/driver-adapter SQLSTATE unwrapping.
  - 3-role PostgreSQL privilege separation (`queueless_migrator` vs non-owner `queueless_app` runtime role + shadow DB), `AuditEvent` `ON DELETE RESTRICT` on `organization_id` and `actor_user_id`, trigger `trg_audit_events_immutable`, and `ORG_ADMIN`-only `GET /api/v1/organizations/:organizationId/audit-events`.
- No application source code, Prisma schemas, database migrations, dependencies, or cloud resources have been created.

## Explicitly Open Design Items (Pending Owner Confirmation)

1. Exact linked `Appointment` status synchronization when a `QueueToken` transitions `IN_SERVICE -> COMPLETED`.
2. Exact linked `Appointment` status synchronization when `QueueSession` closure resolves a token to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE`.

## Decisions & Phase Status

- Phase 0 baseline: Approved on 2026-11-04; DR-01 through DR-14 and reconciliation clarifications applied to documentation on 2026-11-27.
- ADR-004: Accepted on 2026-11-04 with Option 1 selected and updated for CSRF bootstrap, atomic rotation, and password-reset family revocation.
- Phase 1: Not started; awaiting explicit project-owner authorization and resolution of the two open Appointment synchronization items.
- Verification of exact Prisma/pg driver error object properties for SQLSTATE extraction will be confirmed during Phase 1 database client setup.

## Current task

Complete Phase 0 documentation-only reconciliation across ADRs, domain model, API conventions, architecture specs, constitution, and trackers without modifying code or creating commits.

## Next step

Owner reviews reconciled Phase 0 documentation and resolves the two open Appointment synchronization items before authorizing Phase 1 implementation.
