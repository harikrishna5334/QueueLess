# AI Session Handoff - Phase 0 Documentation Reconciliation

- **Date:** 2026-11-27
- **Baseline commit:** `e74298b38464bbc77ceb334d3ecdea1ef8cdbc4a` (`master`)
- **Current phase:** Phase 0 Approved (2026-11-04) & Reconciled (2026-11-27) / Phase 1 Not Started
- **Active task:** Execute approved documentation-only Phase 0 final reconciliation across specs, ADRs, domain model, API conventions, constitution, and trackers

## What changed

- **Schema & Constraint Reconciliation (`adr-002`, `domain-model.md`, `api-conventions.md`, `phase-0-architecture-spec.md`)**:
  - Standardized exact PostgreSQL constraints and API error codes: `uq_appointments_provider_time_exclusion` (`PROVIDER_APPOINTMENT_OVERLAP`), `uq_appointments_patient_time_exclusion` (`PATIENT_APPOINTMENT_OVERLAP`), `uq_provider_session_time_exclusion` (`PROVIDER_QUEUE_SESSION_OVERLAP`), and Prisma `@unique(map: "uq_queue_tokens_appointment_id")` (`APPOINTMENT_ALREADY_HAS_QUEUE_TOKEN`).
  - Added `Provider.locationId` (`ON DELETE RESTRICT`, one location per provider), `ProviderAvailability` (`effectiveStartDate` mandatory, `effectiveEndDate` nullable, non-overlapping ranges), `ProviderAvailabilityException` (`type = FULL_DAY_CLOSED | CUSTOM_HOURS`, `@@unique([providerId, locationId, exceptionDate])`) / `ProviderAvailabilityExceptionInterval` (`reason` nullable & staff-only; DR-08 `Provider FOR UPDATE` active-appointment `409` conflict guard without silent appointment or `QueueSession` mutation), `Appointment.serviceDurationMinutesSnapshot` & nullable `noShowReason`, `QueueSession` (`openedAt`, `closedAt`, `assignedRoom`, `tokenCounter`, nullable `overrideReason`), `QueueToken` (`patientUserId`/`patient_user_id`, integer `tokenNumber` with derived `A-${tokenNumber}`/`W-${tokenNumber}` display, `serviceNameSnapshot`, `serviceDurationMinutesSnapshot`, Prisma `trackingTokenHash` mapped to PostgreSQL `guest_tracking_secret_hash`), `RefreshToken`, `PasswordResetToken`, and `AuditEvent.actorUserId` (`ON DELETE RESTRICT`).
  - Documented 3-role PostgreSQL separation (`queueless_migrator` owner vs non-owner `queueless_app` runtime role + shadow database) and `DATABASE_MIGRATION_URL` vs `DATABASE_URL`.
  - Updated Mermaid ERD in `domain-model.md` Section 2 to match all Phase 1 entities.
- **Auth, CSRF & API Contract Reconciliation (`adr-004`, `api-conventions.md`, `phase-0-architecture-spec.md`, `roadmap.md`)**:
  - Removed erroneous `RFC 7807` descriptions while standardizing `{ "error": { "code", "message" } }` and Prisma/driver-adapter SQLSTATE unwrapping (`pg` / `driverAdapterError`).
  - Documented `POST /api/v1/auth/csrf/bootstrap`, synchronizer `X-CSRF-Token` + `csrfTokenHash`, `SameSite=Lax`, atomic `RefreshToken FOR UPDATE` rotation & reuse family revocation (`403` on invalid CSRF without revoking families), cookie-only `/logout`, 15-min `PasswordResetToken` revoking all active user refresh families on password reset, no `localStorage`/`sessionStorage`, `BroadcastChannel` + Web Locks cross-tab coordination, and Phase 1 rate limiting.
  - Standardized walk-in & tracking endpoints (`POST /api/v1/queue-sessions/:sessionId/walk-ins`, `GET /api/v1/queue-tokens/:tokenId/tracking`, `GET /api/v1/public/queue-tracking`), org-scoped `GET /api/v1/organizations/:organizationId/audit-events` (`ORG_ADMIN` only), existing-`User` provider onboarding, same-provider/same-service rescheduling (`POST /api/v1/appointments/:appointmentId/reschedule`), `POST /api/v1/appointments/:appointmentId/no-show`, `POST /api/v1/queue-tokens/:tokenId/no-show`, `POST /api/v1/queue-tokens/:tokenId/abort-consultation`, and availability/exception/slots endpoints.
- **Queue Lifecycle, Concurrency & Policy Reconciliation (`adr-005`, `adr-006`, `domain-model.md`, `AGENTS.md`)**:
  - Updated `Start Service` protocol to `QueueSession FOR SHARE -> QueueToken FOR UPDATE` with `< 5m` guard (`CALLED_RESPONSE_WINDOW_EXPIRED`), removing the outdated rejection of shared session locks, and updated `QueueToken No-Show` (`POST /api/v1/queue-tokens/:tokenId/no-show`) to `QueueSession FOR SHARE -> Appointment FOR UPDATE (if linked) -> QueueToken FOR UPDATE`.
  - Aligned DR-12 `Pause` rules (`CALLED_TOKEN_PENDING` only when a token is `CALLED`; allowed while `IN_SERVICE` so ongoing consultations finish while `PAUSED`), `Call Next` deterministic tie-breakers (`created_at ASC, id ASC`), `Check-In`/`Walk-In` atomic `tokenCounter` integer `tokenNumber` allocation + rollback semantics, provider deactivation blockers, and `READ COMMITTED` + per-operation isolation matrix (removing blanket `Serializable` from `runWithRetry`).
  - Removed `ACCIDENTAL_CANCELLATION` from reinstatement (`PATIENT_DEPARTED` only; authorized strictly for `ORG_ADMIN` or assigned `PROVIDER`).
  - Preserved the two unresolved Appointment synchronization behaviors explicitly open for owner decision (`QueueToken -> COMPLETED` sync and `QueueSession` closure linked Appointment sync).
  - Updated `system-context.md`, `AGENTS.md`, `PROJECT_CONTEXT.md`, `current-status.md`, and `current-task.md`.

## Verification evidence

- Verified baseline Git commit (`e74298b38464bbc77ceb334d3ecdea1ef8cdbc4a` on `master`) prior to edits.
- Verification suite run on all reconciled Markdown files confirming UTF-8 without BOM, pure ASCII, valid internal links, complete Mermaid ERD blocks, zero stale spec strings, and clean documentation-only `git diff` / `git status` with zero code/package/commit side effects.

## Decisions

- **Approved by Owner (2026-11-04 baseline + DR-01 through DR-14 / 2026-11-27 clarifications)**:
  - All Phase 0 ADRs (ADR-001 through ADR-009) `Accepted`.
  - Exclusion constraints, `uq_queue_tokens_appointment_id`, `trackingTokenHash` -> `guest_tracking_secret_hash`, `openedAt`/`closedAt`/`tokenCounter`/integer `tokenNumber`/`assignedRoom`/`overrideReason`, `Start Service` `QueueSession FOR SHARE`, DR-12 `Pause` (`CALLED_TOKEN_PENDING` only; allowed during `IN_SERVICE`), `PATIENT_DEPARTED`-only reinstatement, CSRF bootstrap + refresh rotation + password-reset family revocation, `ORG_ADMIN` audit access, single-location `Provider`, existing-`User` provider onboarding, deactivation blockers without silent appointment cancellation, same-provider/same-service reschedule, optional `noShowReason`, and effective weekly availability + exceptions documented.
- **Explicitly Open Design Items Pending Owner Approval**:
  1. Exact linked `Appointment` status synchronization when a `QueueToken` transitions `IN_SERVICE -> COMPLETED`.
  2. Exact linked `Appointment` status synchronization when `QueueSession` closure resolves a token to `UNSERVED_CLINIC_CLOSED` or `NO_SHOW_UNRESPONSIVE`.

## Blockers and risks

- Two open Appointment synchronization decisions should be confirmed by the owner before Phase 1 implementation begins. Phase 1 implementation remains awaiting explicit project-owner authorization.

## Next exact step

Owner reviews the reconciled documentation set and decides the two open Appointment synchronization items before authorizing Phase 1 implementation (or committing the documentation updates).

## Owner approval needed?

- Yes: confirm the two open Appointment synchronization items and explicitly authorize Phase 1 implementation (or approve committing the documentation changes).
