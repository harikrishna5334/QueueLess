# QueueLess - Project Context

## Purpose

Build a portfolio-grade appointment-booking and provider-specific live-queue platform. Healthcare is fictional demonstration domain only; this is not a medical-record system.

## Learning priorities

1. Backend Node.js and TypeScript.
2. PostgreSQL, relational modelling, API design, auth and concurrency.
3. Event-driven architecture with Kafka and Kafka Connect/CDC.
4. DevOps: Docker, CI/CD, AWS, Terraform, observability, Kubernetes.
5. React frontend as a polished supporting product layer.

## Architecture progression

Modular monolith -> real-time modular monolith -> Kafka/event-driven processing -> workers and notifications -> application containers -> CI/CD -> AWS -> Terraform -> observability -> Kubernetes/Helm.

## Initial stack (proposed direction; phase-gated)

- Web: React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query, React Hook Form, Zod, Vitest, React Testing Library.
- API: Node.js, TypeScript, Express, Zod, Prisma, PostgreSQL, JWT, structured logging, OpenAPI/Swagger, Vitest, Supertest.
- Later: Redis, WebSockets, Kafka/KafkaJS, Kafka Connect, PostgreSQL CDC, workers, retries, DLQ, Docker, GitHub Actions, AWS, Terraform, OpenTelemetry, Prometheus, Grafana, Loki, Kubernetes, Helm.

## Core domain decisions

- Roles: PATIENT, PROVIDER, ORG_ADMIN. Universal User identity; patients self-register globally without organization binding.
- Organization owns locations and staff relationships; no advanced enterprise multi-tenancy.
- Provider is an organization-scoped profile linked to a User (`@@unique([userId, organizationId])`) and assigned to a single `Location` (`locationId`, `ON DELETE RESTRICT`); onboarding allows creating a new `User` or linking an existing verified `User`. A user may practice at multiple organizations.
- Dual memberships permitted: a user may hold both `ORG_ADMIN` and `PROVIDER` memberships in the same organization (`@@unique([userId, organizationId, role])`).
- A Service may be offered by multiple Providers through ProviderService; duration belongs to Service and is snapshotted onto Appointment (`serviceDurationMinutesSnapshot`) and QueueToken (`serviceNameSnapshot`, `serviceDurationMinutesSnapshot`).
- Appointment and QueueToken are separate concepts (`@unique(map: "uq_queue_tokens_appointment_id")` enforces 1:1 link; `uq_appointments_provider_time_exclusion` and `uq_appointments_patient_time_exclusion` prevent overlapping `BOOKED`/`CHECKED_IN` appointments).
- Appointment patients receive a sequential integer `QueueToken.tokenNumber` (`tokenCounter` on `QueueSession`; displayed as `A-${tokenNumber}`) at check-in; walk-ins (`POST /api/v1/queue-sessions/:sessionId/walk-ins`; displayed as `W-${tokenNumber}`) can join without an appointment.
- Guest walk-ins (`patientUserId == NULL`) track status via `GET /api/v1/public/queue-tracking` with 256-bit CSPRNG secrets (persisted via Prisma `trackingTokenHash` mapped to PostgreSQL `guest_tracking_secret_hash`, submitted via `X-Queue-Tracking-Token` header, never logged). Registered patients track via `GET /api/v1/queue-tokens/:tokenId/tracking` with ownership verification.
- Queues are provider-specific in Phase 1. Providers configure recurring weekly `ProviderAvailability` (`effectiveStartDate`, nullable `effectiveEndDate`, non-overlapping ranges) plus date-level `ProviderAvailabilityException` (`@@unique([providerId, locationId, exceptionDate])`; `type` enum `FULL_DAY_CLOSED` with zero child intervals, or `CUSTOM_HOURS` with one or more `ProviderAvailabilityExceptionInterval` child rows replacing recurring availability for that date; optional staff-only `reason`). Creating, updating, or deleting availability or exceptions acquires `Provider FOR UPDATE`, validates active `BOOKED` and `CHECKED_IN` appointments against the proposed schedule, rejects conflicts with HTTP 409, and never silently alters appointments or `QueueSession` records.
- Queue ordering uses hybrid FIFO: one-time recalled priority tokens first (`priority_next = TRUE`), oldest `recalled_at` first, then FIFO by `queue_order_time ASC, created_at ASC, id ASC`. Priority is consumed when called. Reinstated tokens rejoin at the ordinary queue tail. Wait time is estimated dynamically per-token using `serviceDurationMinutesSnapshot` plus remaining active consultation estimate (for `IN_SERVICE`, elapsed time starts at `serviceStartedAt` and clamps to 0 if overrunning; for `CALLED`, consultation may not have begun, so elapsed time since `calledAt` is not subtracted and the estimate is less certain until service starts).
- Appointment states: BOOKED, CHECKED_IN, CANCELLED, NO_SHOW, COMPLETED. Rescheduling (`BOOKED -> BOOKED`) is restricted to the same provider and same service. Optional nullable `noShowReason` is recorded only for appointment-specific `NO_SHOW` (`POST /api/v1/appointments/:appointmentId/no-show`). Two linked `Appointment` sync behaviors remain explicitly open pending owner approval: sync on `QueueToken -> COMPLETED` and sync on `QueueSession` closure resolution (`UNSERVED_CLINIC_CLOSED` / `NO_SHOW_UNRESPONSIVE`).
- QueueSession states: SCHEDULED, OPEN, PAUSED, CLOSED, VOIDED. Tracks `openedAt` (first transition to `OPEN`), `closedAt`, `assignedRoom`, `tokenCounter`, and nullable `overrideReason` (mandatory if scheduled outside effective availability and applicable exceptions). `Pause` is permitted while `IN_SERVICE` (ongoing consultation finishes while `PAUSED`) and rejects only when any token is `CALLED` (`409` `CALLED_TOKEN_PENDING`). `ORG_ADMIN` may void only while SCHEDULED and `tokenCounter = 0`.
- QueueToken states: WAITING, CALLED, IN_SERVICE, COMPLETED, SKIPPED, CANCELLED.
- Approved timing rules: Check-in window is inclusive at both boundaries (`scheduledStartTime - 15 minutes <= NOW() <= scheduledStartTime + 15 minutes`, `APPOINTMENT_CHECKIN_GRACE_MINUTES = 15`; does not extend to `scheduledEndTime`; pre-check-in `NO_SHOW` allowed only when `NOW() > scheduledStartTime + 15 minutes`); call response window is 5 min (`CALLED_RESPONSE_WINDOW_MINUTES = 5`, `Start Service` requires `NOW() < calledAt + 5 min`, skip requires `NOW() >= calledAt + 5 min`); skipped return window is 30 min (`SKIPPED_RETURN_WINDOW_MINUTES = 30`: recall allowed through `NOW() <= skippedAt + 30 min`, `NO_SHOW_UNRESPONSIVE` via `POST /api/v1/queue-tokens/:tokenId/no-show` permitted only when `NOW() > skippedAt + 30 min` while `OPEN` under `QueueSession FOR SHARE -> Appointment FOR UPDATE -> QueueToken FOR UPDATE`, defaults to `UNSERVED_CLINIC_CLOSED` if session closes while `NOW() <= skippedAt + 30 min`).
- WAITING tokens are never marked `NO_SHOW_UNRESPONSIVE`.
- Reinstatement: Maximum 2 reinstatements per token (`reinstatementCount < 2` pre-increment guard; maximum resulting count is 2) while session is `OPEN`, authorized for `ORG_ADMIN` or assigned `PROVIDER`, eligible strictly for `PATIENT_DEPARTED` (`ACCIDENTAL_CANCELLATION` is removed; `NO_SHOW_UNRESPONSIVE`, `CONSULTATION_ABORTED`, and `UNSERVED_CLINIC_CLOSED` are permanently ineligible).
- Use UUID identifiers and UTC timestamps. Queue sessions use half-open intervals `[startTime, endTime)` with `uq_provider_session_time_exclusion` (`WHERE (status != 'VOIDED')`) and `CHECK (start_time < end_time)`.
- Auth & CSRF: ADR-004 Option 1 with `HttpOnly`, `SameSite=Lax`, `Path=/api/v1/auth` refresh cookies, synchronizer-token CSRF (`X-CSRF-Token` + `csrfTokenHash`), `POST /api/v1/auth/csrf/bootstrap`, atomic `RefreshToken FOR UPDATE` rotation and family reuse revocation, cookie-only `/logout`, and password reset revoking all active refresh-token families for the user.
- Concurrency & locking: Default `READ COMMITTED` with explicit row locks in hierarchy `Organization -> Provider -> OrganizationMembership -> QueueSession -> Appointment -> QueueToken` (`ORDER BY id ASC` within an entity). `Start Service` and `QueueToken No-Show` acquire `QueueSession FOR SHARE` before downstream locks (`Start Service`: `QueueSession FOR SHARE -> QueueToken FOR UPDATE`; `QueueToken No-Show`: `QueueSession FOR SHARE -> Appointment FOR UPDATE (if linked) -> QueueToken FOR UPDATE`) so concurrent `Pause` and `Session Closure` (`QueueSession FOR UPDATE`) cannot change session state mid-transaction. `Pause`, `Call Next`, check-in/walk-in `tokenCounter`, `Reinstatement`, and `Session Closure` serialize on `QueueSession FOR UPDATE`. `Provider FOR UPDATE` serializes deactivation (blocked by any `SCHEDULED`/`OPEN`/`PAUSED` session, unresolved `CHECKED_IN` appointment, future `BOOKED` appointment, or `BOOKED` appointment within its inclusive check-in window, without auto-cancelling appointments) and availability/exception mutations against `Provider FOR SHARE` booking/rescheduling/session creation. The analyzed queue lifecycle paths follow their documented lock acquisition order and deterministic PK ordering, subject to the stated assumptions.
- `AuditEvent` is an immutable write-once ledger (`ON DELETE RESTRICT` on `organization_id` and `actor_user_id`, trigger `trg_audit_events_immutable` with SQLSTATE `P0001` contract message, 3-role DB separation between `queueless_migrator` and non-owner `queueless_app`). `GET /api/v1/organizations/:organizationId/audit-events` is strictly `ORG_ADMIN`-only. `OutboxEvent` is deferred to Phase 4.
- Standard error envelope `{ "error": { "code", "message" } }` (not RFC 7807).
- Use synthetic fictional data only. No clinical records, real patient data, payments, billing, subscriptions or SMS implementation.

## Phase roadmap

0. Architecture and planning.
1. React + Node.js + PostgreSQL modular monolith.
2. Production quality, validation, security, testing, UX.
3. Redis + WebSockets + synthetic traffic simulator.
4. Kafka fundamentals using local Docker Compose (OutboxEvent introduced).
5. Kafka Connect + PostgreSQL CDC using local Docker Compose.
6. Workers, in-app/email notifications, retries and DLQ.
7. Application containerization.
8. GitHub Actions CI/CD.
9. AWS deployment.
10. Terraform.
11. Observability.
12. Local Kubernetes/Helm; managed Kubernetes optional.

## Rules

- Read `AGENTS.md` and the active task before work.
- Phase 0 is documentation only. Do not create app code, dependencies, Prisma schema/migrations, initialize databases, or provision infrastructure.
- Explain plans and acceptance criteria before changing files.
- Ask approval for architecture, security, dependency, cost, or scope changes.
- Never claim unverified work or tests.
- Keep the repository model-independent; files and Git are the source of truth.
- Do not run paid cloud provisioning or Terraform apply without explicit approval.

## Current state

See `docs/project-context/current-status.md`. If anything here conflicts with the constitution or a later owner-approved ADR, report the conflict instead of silently resolving it.
