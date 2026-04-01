# Security and Exceptions

## Security Decision Gate
- Choose the authentication profile before generating auth code or package structure.
- Match the profile to the caller type, trust boundary, deployment model, and identity source.
- Reuse an existing repo-wide security model unless there is a clear reason to replace it.

## Security Profiles
### Session Cookie
- Use for same-site admin systems, intranet backoffice applications, or BFF-controlled browser flows.
- Prefer server-managed session state and secure cookies.
- Do not use when mobile apps or third-party clients must call the API directly with their own credentials.

### Access And Refresh Token
- Use for public user-facing APIs, mobile apps, cross-origin clients, or multi-device user sessions.
- Default the access token to JWT carried through `Authorization: Bearer`.
- Allow the refresh token to be either JWT or an opaque random token, but keep its verification contract explicit and stable.
- Require refresh-token rotation, explicit revocation, and server-side validity checks.
- Do not use when the system is a same-site admin console, a pure BFF session flow, or an external IdP already owns session lifecycle.

### External IdP
- Use for OIDC, SAML, or enterprise SSO environments where identity lifecycle is owned by a central platform.
- Keep local authorization and application roles explicit even when authentication is delegated.
- Do not build a parallel local login, refresh-token, or password flow unless the business requirement is explicit.

### Machine To Machine
- Use for scheduled jobs, service accounts, backend integrations, or client-credentials-style machine calls.
- Keep machine credentials and end-user session credentials as separate models.
- Do not reuse end-user refresh-token flows for pure system integrations.

## Shared Security Baseline
- Default to Spring Security and align session policy with the chosen profile.
- Keep endpoint allowlists in `SecurityConfig`.
- Put authorization checks in security rules, method security, or services, not in controllers.

## Access And Refresh Token Boundary Rules
- Accept access tokens on normal business endpoints; do not use refresh tokens as general API credentials.
- Restrict refresh tokens to authentication endpoints such as login, token refresh, logout, and session/device management.
- Keep access-token TTL short and refresh-token TTL longer, with different issuance and validation rules.
- Centralize refresh-token persistence and naming in a dedicated store or adapter.

## Current User Extraction
- Prefer `@AuthenticationPrincipal Jwt`, `Principal`, or an equivalent adapter that matches the chosen authentication profile.
- Resolve the current user into a stable identifier in the controller, then pass that identifier into services.
- Keep services free of transport-specific auth objects unless a dedicated adapter is part of the contract.

## Exception Baseline
- Use `BusinessException` for business rule failures.
- Use `ErrorCode` or an equivalent stable vocabulary for machine-readable error identity.
- Translate validation, business, and general application failures in one `GlobalExceptionHandler`.
- Handle authentication failures with the security filter chain, typically through `AuthenticationEntryPoint` for `401`.
- Handle authorization failures with the security filter chain, typically through `AccessDeniedHandler` for `403`.

## Safety Rules
- Do not leak stack traces, SQL errors, token contents, or SDK details to API clients.
- Do not hardcode role logic in controllers.
- Do not treat refresh-token storage as optional when the access-plus-refresh-token design requires rotation or revocation.
- Do not make access tokens long-lived to avoid implementing refresh flow correctly.
- Do not implement a local login flow when an external IdP already owns authentication unless the requirement is explicit.
- Do not apply end-user session patterns to machine callers.
- Keep security-sensitive identifiers stable and explicit across module boundaries.
