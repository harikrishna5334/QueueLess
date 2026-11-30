# ADR-004: JWT Authentication and Client Token Storage Strategy

- **Status:** Accepted
- **Date:** 2026-11-04
- **Approval:** Owner Approved (Option 1 Selected)

## Context
QueueLess requires stateless, secure authentication for registered Patients and Staff (`PROVIDER`, `ORG_ADMIN`). Passwords must be hashed using a modern, memory-hard algorithm (Argon2id).

While JSON Web Tokens (JWT) are agreed for token verification, the client-side storage mechanism, token refresh lifecycle, and cross-site threat profile require an explicit security and architectural trade-off analysis before implementation in Phase 1.

## Decision Options

### Option 1 (Selected): In-Memory Access Token + HttpOnly Refresh Cookie
- **Access Token**: Short-lived JWT (15-minute expiration). Stored in client memory (JavaScript closure or React application state, shared across tabs only in memory via `BroadcastChannel` and Web Locks coordination). Transmitted in the standard `Authorization: Bearer <token>` header for API requests. Never persisted in `localStorage`.
- **Refresh Token**: Long-lived random cryptographic token (7-day expiration). Stored in an `HttpOnly`, `SameSite=Lax` (under a same-site deployment assumption) cookie with `Path=/api/v1/auth`. `Secure=true` is mandatory in production and local HTTPS (`Secure=false` is permitted only in explicit local HTTP development; production startup must reject `Secure=false`). Persisted in a database `refresh_tokens` table (`id`, `userId`, `tokenHash`, `familyId`, `expiresAt`, `usedAt`, `revokedAt`, `replacedByTokenId`, `createdAt`, `csrfTokenHash`) with one-time rotation, family tracking, and reuse detection.
- **Refresh, Rotation & Logout Flow**:
  - **Bootstrap (`POST /api/v1/auth/csrf/bootstrap`)**: Validates the exact `Origin` allowlist (`Referer` fallback only when `Origin` is absent; reject when both are absent), requires a valid `HttpOnly` refresh cookie, generates a new synchronizer token, stores only its SHA-256 hash in `RefreshToken.csrfTokenHash`, and returns the plaintext token for frontend in-memory use without rotating the refresh-token session.
  - **Refresh (`POST /api/v1/auth/refresh`)**:
    1. Validate `Origin`/`Referer` and matching synchronizer CSRF token **before** treating a consumed-token presentation as reuse. An invalid CSRF token must return `403` and **must not** revoke a token family.
    2. Lock the refresh-token row using `SELECT ... FOR UPDATE`, then re-read and validate token state after acquiring the lock.
    3. Consumed token records are retained (`usedAt`, `replacedByTokenId`) for reuse detection with **no refresh grace period**. If a consumed token is re-presented with valid `Origin`/`Referer` and matching CSRF, revoke the entire token family (`revokedAt = NOW()`).
    4. Otherwise, atomically mark the current record consumed, create the replacement `RefreshToken` linked to the same `familyId` (`replacedByTokenId`), and rotate `csrfTokenHash`.
  - **Cross-Tab Coordination**: `BroadcastChannel` and Web Locks API serialize bootstrap and refresh, share in-memory access and CSRF tokens across tabs, request credentials from an active tab before calling bootstrap in a new tab, broadcast rotated credentials after refresh, and propagate cross-tab invalidation on logout/revocation/bootstrap.
  - **Logout (`POST /api/v1/auth/logout`)**: Works without requiring a valid access JWT; authenticates using the `HttpOnly` refresh cookie, validates `Origin`/`Referer` and synchronizer CSRF, revokes the token family, and clears the cookie.
  - **Password Reset (`PasswordResetToken`)**: Tokens (`id`, `userId`, `tokenHash`, `expiresAt`, `usedAt`, `revokedAt`, `createdAt`) use SHA-256 hashes only, expire after 15 minutes, invalidate prior outstanding reset tokens upon a new reset request, and **revoke all active refresh-token families belonging to that user** upon successful password reset. Phase 1 uses dev-only logging (no real email delivery).
- **Cookie Transmission Scope vs. Authentication Usage**:
  - The cookie `Path=/api/v1/auth` attribute limits where browsers attach the cookie, ensuring user agents do not send it to general API routes (e.g. `/api/v1/appointments`, `/api/v1/queue-tokens`).
  - However, the `Path` attribute limits transmission across path prefixes; it does not itself guarantee that only two endpoints receive it (browsers attach matching cookies to any request under `/api/v1/auth/*`, including login or registration).
  - Therefore, the server explicitly decouples cookie transmission from credential consumption:
    1. The refresh cookie is consumed as an authentication or authorization credential strictly by:
       - `POST /api/v1/auth/refresh`
       - `POST /api/v1/auth/logout`
       *(and required as session-binding cookie context for `POST /api/v1/auth/csrf/bootstrap` without rotating the session).*
    2. Other authentication endpoints (such as `POST /api/v1/auth/login`, `POST /api/v1/auth/register`, or password reset) must not use the refresh cookie as an authentication or authorization credential, ignoring any received refresh cookie.
    3. All cookie-authenticated state-changing endpoints (`/refresh`, `/logout`, `/csrf/bootstrap`) must strictly enforce the documented `Origin`/`Referer` validation and CSRF controls.
- **Rate Limiting**: Phase 1 applies an in-memory rate limiter on login, registration, forgot/reset password, and refresh endpoints (and public guest queue tracking), migrating to a Redis-backed distributed limiter in Phase 3.
- **Security Profile & Threat Analysis**:
  - **XSS Considerations**: Neither in-memory storage nor HttpOnly cookies provide complete immunity to Cross-Site Scripting (XSS). An `HttpOnly` flag prevents client-side JavaScript from reading the cookie value directly, preventing trivial exfiltration of the persistent refresh token string. However, if malicious JavaScript executes in the application context (via XSS), an attacker can still execute authenticated actions in the browser context (e.g. invoking API endpoints using the active session or issuing requests to `/api/v1/auth/refresh` to obtain valid access tokens). Furthermore, an in-memory access token is not directly persistent across page reloads or stored on disk, but it can be accessed or intercepted while held in memory by malicious code executing within the application context.
  - **CSRF Considerations**: General API endpoints authenticated via `Authorization: Bearer <token>` headers are resistant to ambient-credential cross-site request forgery because browsers do not automatically attach custom `Authorization` headers on cross-origin requests. Although the browser attaches the cookie to requests under `/api/v1/auth`, only endpoints that consume ambient credentials for authentication are subject to CSRF risks. Because the server strictly restricts refresh cookie authentication to `POST /api/v1/auth/refresh` and `POST /api/v1/auth/logout` (plus `POST /api/v1/auth/csrf/bootstrap`), CSRF exposure is confined to these endpoints, which must enforce appropriate protections:
    - **Primary Server-Side Origin/Referer Validation**: The server enforces this exact validation sequence for cookie-authenticated state-changing endpoints:
      1. If an `Origin` header is present, validate it against an exact server-side allowlist of trusted application origins.
      2. If `Origin` is absent, validate the `Referer` origin against the same allowlist.
      3. If both `Origin` and `Referer` headers are absent, reject the request.
      4. Reject malformed origins, untrusted origins, and any requests that fail validation.
      5. Do not use substring matching or permissive wildcard matching for trusted origins.
    - **Defense in Depth via SameSite=Lax**: QueueLess uses `SameSite=Lax` under a same-site deployment assumption as defense in depth, not as a replacement for explicit server-side `Origin`/`Referer` validation and synchronizer CSRF controls:
      - `SameSite=Lax` permits cookies in certain cross-site top-level navigations using safe HTTP methods (e.g. following a top-level link), while generally excluding cookies from cross-site subrequests (e.g. images, iframes, embedded resources, scripts) and cross-site `POST` requests.
      - Because QueueLess refresh, logout, and CSRF bootstrap endpoints use `POST`, `SameSite=Lax` helps reduce CSRF exposure by preventing browsers from attaching the refresh cookie on cross-site `POST` requests, without treating `SameSite` as standalone protection.
    - **Mandatory Synchronizer-Token CSRF Verification**: `POST /api/v1/auth/refresh` and `POST /api/v1/auth/logout` strictly require synchronizer-token CSRF verification against the SHA-256 `csrfTokenHash` stored with the refresh-token session, ensuring requests originate from legitimate client application instances and preventing invalid CSRF submissions from triggering family revocation.
    - **Custom Request Headers**: Custom headers (such as `X-Requested-With` or `X-CSRF-Token`) must not be presented as standalone CSRF protection; their effectiveness strictly depends on mandatory server-side enforcement paired with a restrictive CORS policy that prevents unauthorized cross-origin preflights from setting custom headers.

### Option 2: Dual HttpOnly Cookies (Access & Refresh)
- Both access and refresh tokens are stored in `HttpOnly`, `Secure`, `SameSite=Strict` cookies.
- The browser automatically attaches authentication cookies on all API requests.
- **Security Profile & Threat Analysis**:
  - **XSS Considerations**: `HttpOnly` prevents direct JavaScript token string extraction, but does not prevent an attacker with XSS execution from issuing authenticated browser requests using the victim's ambient credentials.
  - **CSRF Considerations**: Because ambient credentials are sent automatically on all requests, **all state-changing API endpoints** across the entire application are exposed to CSRF risks. This requires comprehensive CSRF mitigation across every route (strict Origin allowlist verification, synchronizer tokens, and restrictive CORS rules).

### Option 3: LocalStorage Access & Refresh Tokens
- Both tokens stored in browser `localStorage`.
- **Security Profile**: Persistent tokens stored in browser `localStorage` are directly accessible via the DOM storage API (`localStorage.getItem(...)`). Malicious JavaScript executing in the application's origin during an XSS compromise can read and exfiltrate persistent tokens, granting an attacker continued access even after the browser session closes. Strongly discouraged for production-grade authentication.

## Password Hashing Decision
- All user passwords must be hashed using **Argon2id** (`argon2` npm package) with parameters calibrated for local development and production security (memory cost: 64MB, time cost: 3 iterations, parallelism: 1).
- Plain SHA-256 and unsalted MD5/bcrypt are prohibited.

## Consequences & Trade-offs
- **Option 1 (Memory + HttpOnly Refresh)**: Selected by project owner on 2026-11-04. Storing short-lived access tokens in memory limits token persistence. While the browser's cookie `Path=/api/v1/auth` transmits the cookie to requests matching that path prefix, the server consumes the refresh cookie for authentication strictly on `POST /api/v1/auth/refresh` and `POST /api/v1/auth/logout` (and binds it for `POST /api/v1/auth/csrf/bootstrap` without rotating the session), ignoring it on all other endpoints. This confines CSRF exposure to these endpoints (where explicit `Origin`/`Referer` allowlisting, `SameSite=Lax` defense in depth, and synchronizer-token CSRF verification against `RefreshToken.csrfTokenHash` are enforced), avoiding ambient-credential CSRF risks across the rest of the application. In-memory access and CSRF tokens require a silent bootstrap/refresh flow on page reload and cross-tab coordination (`BroadcastChannel` + Web Locks API), handled via TanStack Query and HTTP client interceptors.
- **Status**: Accepted on 2026-11-04 (with November 2026 implementation clarifications). The project owner has explicitly selected Option 1 (In-Memory Access Token + HttpOnly Refresh Cookie) with all documented security controls (`SameSite=Lax`, synchronizer-token CSRF + `csrfTokenHash` rotation, `POST /api/v1/auth/csrf/bootstrap`, no refresh grace period, family revocation on valid-CSRF reuse, cookie-authenticated `/logout`, password-reset family revocation, `Secure` production validation, and Phase 1 rate limiting).
