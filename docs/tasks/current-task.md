# Current Task - Phase 0 Final Documentation Reconciliation

## Objective

Reconcile existing Phase 0 documentation (ADRs, domain model, API conventions, architecture specs, constitution, roadmap, and status/handoff trackers) against committed Git baseline `e74298b38464bbc77ceb334d3ecdea1ef8cdbc4a` to incorporate owner-approved decisions DR-01 through DR-14 and 2026-11-27 clarifications, while leaving two Appointment synchronization behaviors explicitly open for owner confirmation.

## Allowed scope

- Updating existing Markdown documentation files in `docs/` (`decisions/`, `domain/`, `api/`, `architecture/`, `phases/`, `project-context/`, `tasks/`) and root documentation (`AGENTS.md`, `PROJECT_CONTEXT.md`).
- Verifying cross-document status consistency, pure-ASCII UTF-8 encoding, link integrity, and Git working-tree diff.

## Not allowed

- Creating new Markdown or repository files.
- Editing `.gitignore`, `LICENSE`, or `SECURITY.md`.
- Creating application source code or package manifests.
- Installing dependencies.
- Creating Prisma schemas, migrations, or database initialization.
- Advancing to Phase 1 implementation without explicit authorization.
- Creating Git commits, tags, branches, or pushes.
- Silently resolving the two open Appointment synchronization items.

## Acceptance criteria

- All 14 authorized existing documentation files updated in dependency order.
- Owner-approved constraint names, API error codes, CSRF/refresh rotation/password-reset revocation rules, `{ error: { code, message } }` envelope, `Start Service` `FOR SHARE` protocol, DR-12 `Pause` rules (`CALLED_TOKEN_PENDING` only; allowed during `IN_SERVICE`), per-operation queue lifecycle locking & post-lock revalidation, provider deactivation blockers, DR-08 availability/exception `409` conflict guard & `type = FULL_DAY_CLOSED | CUSTOM_HOURS` representation, walk-in/tracking endpoints, integer `tokenNumber` (`A-${tokenNumber}` / `W-${tokenNumber}`), `trackingTokenHash` -> `guest_tracking_secret_hash`, and 3-role PostgreSQL separation accurately documented.
- Reinstatement strictly restricted to `PATIENT_DEPARTED` (`ACCIDENTAL_CANCELLATION` removed) for `ORG_ADMIN` or assigned `PROVIDER`.
- Both unresolved Appointment synchronization items explicitly flagged open for owner confirmation.
- All Markdown files verified as valid UTF-8 without BOM, pure ASCII, zero mojibake, and zero broken internal links.
- Zero application code, zero package changes, zero untracked files, and no new Git commits beyond `e74298b`.

## Completion evidence

- Working tree contains only edits to the 14 authorized existing documentation files against `HEAD` `e74298b38464bbc77ceb334d3ecdea1ef8cdbc4a`.
- Python checks confirm clean UTF-8 without BOM, pure ASCII, valid Mermaid ERD entities, zero broken links, and zero stale specification strings.
