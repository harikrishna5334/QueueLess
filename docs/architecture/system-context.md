# System Context

**Status:** Approved for Phase 0.

QueueLess is a portfolio-grade appointment and live-queue management platform demonstrating backend Node.js engineering, PostgreSQL relational modeling, concurrency control, event-driven architecture, and cloud infrastructure. Healthcare is used strictly as a fictional demonstration domain.

## Primary Actors

| Actor | Description & Role | Primary Capabilities |
| :--- | :--- | :--- |
| **Patient (Authenticated)** | Self-registered public user. Universal platform identity. | Discovers clinics, services, and available booking slots; books and reschedules appointments (`BOOKED`); checks in within `[Start - 15m, Start + 15m]`; monitors personal queue status via `GET /api/v1/queue-tokens/:tokenId/tracking`; cancels own bookings/tokens. |
| **Guest Walk-In (Unauthenticated)** | In-person visitor without a platform user account. | Joins open queue via clinic kiosk/desk (`POST /api/v1/queue-sessions/:sessionId/walk-ins`); receives sequential token number and 256-bit CSPRNG tracking secret; monitors live PII-free queue status via `GET /api/v1/public/queue-tracking` (`X-Queue-Tracking-Token` header). |
| **Provider** | Clinician assigned to one clinic location (`Provider.locationId`) and anchored to `PROVIDER` membership. | Manages assigned shift queues (open, pause, resume, close); calls next patient; starts service (`< 5m`); skips absent patients; recalls skipped patients; completes or aborts consultations; reinstates eligible `PATIENT_DEPARTED` tokens. |
| **Organization Administrator** | Staff member holding `ORG_ADMIN` membership in an organization. | Manages clinic locations, services, provider accounts (new or existing verified `User`), and availability/exceptions; schedules or voids sessions; deactivates providers (`FOR UPDATE`); inspects org-scoped `AuditEvent` history (`GET /api/v1/organizations/:organizationId/audit-events`); reinstates eligible `PATIENT_DEPARTED` tokens. |

## System Context Diagram (C4 Level 1)

```mermaid
flowchart TD
    Patient["Patient (Authenticated)<br>[Web Browser]"]
    WalkIn["Guest Walk-In<br>[Mobile / Kiosk]"]
    Provider["Provider (Clinician)<br>[Web Browser]"]
    Admin["Org Administrator<br>[Web Browser]"]

    subgraph QueueLessSystem ["QueueLess Platform Boundary"]
        WebClient["QueueLess Web Frontend<br>[React, TypeScript, Vite, Tailwind CSS]"]
        APIServer["QueueLess Modular Monolith API<br>[Node.js, Express, TypeScript, Zod]"]
        DB[(PostgreSQL Database<br>Prisma ORM & Raw Constraints)]
    end

    Patient -->|"Books/reschedules appointments, checks in, tracks token"| WebClient
    WalkIn -->|"Polls PII-free public tracking via X-Queue-Tracking-Token"| WebClient
    Provider -->|"Calls next, starts service, skips, recalls, completes"| WebClient
    Admin -->|"Manages org setup, providers, shifts, audit history"| WebClient

    WebClient -->|"REST API (/api/v1/) with Bearer JWT, HttpOnly Cookie+CSRF, or Tracking Header"| APIServer
    APIServer -->|"Queries, Row Locks (FOR UPDATE/SHARE), Exclusion Constraints"| DB
```

## Phase 1 Boundary

In Phase 1, the entire system operates as a **single modular monolith**:
- **Frontend (`apps/web`)**: Single-page application built with React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, and React Router.
- **Backend API (`apps/api`)**: Node.js, Express, TypeScript, and Zod for schema validation.
- **Data Persistence**: Single PostgreSQL database managed via Prisma ORM for type-safe queries, augmented with custom raw SQL migrations for advanced relational constraints (`btree_gist` exclusion constraints, partial unique indexes, composite foreign keys, and trigger-locked audit tables).

## Later Additions (Phased Progression)

The following architectural components are strictly phase-gated and must not be implemented in Phase 1:
- **Phase 3**: Redis (caching and pub/sub) + WebSockets (real-time live queue push updates) + Synthetic Traffic Simulator.
- **Phase 4**: Apache Kafka + KafkaJS + Transactional Outbox pattern (`outbox_events`).
- **Phase 5**: Kafka Connect + PostgreSQL CDC (Change Data Capture via Debezium).
- **Phase 6**: Dedicated background workers, retry policies, Dead Letter Queues (DLQ), email notifications.
- **Phase 7**: Application containerization (multi-stage Docker builds, Docker Compose).
- **Phase 8**: GitHub Actions CI/CD pipelines.
- **Phase 9**: AWS cloud infrastructure provisioning.
- **Phase 10**: Terraform Infrastructure as Code (IaC).
- **Phase 11**: OpenTelemetry, Prometheus, Grafana, Loki (Observability).
- **Phase 12**: Local Kubernetes (Kind/k3s) and Helm deployment.

## Permanent Scope Exclusions

The following capabilities are permanently out of scope:
- Real patient records, medical charts, diagnoses, prescriptions, lab results, or clinical notes.
- Payments, invoicing, billing, insurance claims, subscriptions, or payment gateways.
- SMS gateway integration (excluded due to carrier fees and lack of durable free tiers; in-app and email used in Phase 6).
- Enterprise SSO, multi-tenant databases, or tenant-routing gateways.
- Microservices architectures from Day 1.
