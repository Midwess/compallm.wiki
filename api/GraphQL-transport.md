# GraphQL HTTP transport

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Application API](https://github.com/Midwess/compallm/wiki/API-reference) → HTTP transport

## Endpoint and operations

Use one POST /api/graphql endpoint with a single JSON request: query, optional variables, and optional operationName. Application before_routes owns routing, middleware and body limits; endpoint.rs only executes Juniper and adapts the response. GET, transport batches, subscriptions and a browser IDE remain disabled.

Restore the seven previously mounted authentication capabilities:

| GraphQL field | Credential policy | Result |
| --- | --- | --- |
| Query.session | Current user access, eligible cookie renewal | String session/user/organization IDs and organization name |
| Mutation.signupEmailRequest(input: EmailInput!) | Public | Email challenge lifetime; token only in TOKEN delivery |
| Mutation.signinEmailRequest(input: EmailInput!) | Public | Same challenge contract, requiring an existing active account |
| Mutation.signupEmailConfirm(input: EmailCodeInput!) | Verified encrypted OTP | Access/refresh lifetimes and optional token values |
| Mutation.signinEmailConfirm(input: EmailCodeInput!) | Verified encrypted OTP | Same credential result for an existing account |
| Mutation.sessionRefresh | Explicit refresh Bearer only | Both credentials and lifetimes; no cookie changes |
| Mutation.sessionRevoke | Current user access | Boolean acknowledgement; cookie-mode clears cookies after success |

Provider endpoints previously had documentation declarations but no mounted handlers. Their Rust GraphQL contracts remain available for generation; provider runtime operations, organization switching and OAuth remain separate work. The restoration is implemented; backend verification uses mock-backed HTTP requests rather than a running database.

## Credential selection and context

A GraphQL-specific Axum middleware parses the bounded request with the shared schema's Juniper limits, selects the requested operation by operationName, and expands root aliases/fragments to choose its credential policy. Queries, including introspection, require user access. Each authentication mutation operation must contain exactly one root field occurrence; reject combined/aliased authentication writes before any effect, including roots hidden behind directives. Invalid or ambiguous operations fail without issuing credentials. Schema and variable validation still precede resolver execution.

The middleware delegates verification to the shared HTTP Authentication boundary and executes downstream work inside the existing scoped DbContext, without a transaction. Public code requests do not require or renew an existing browser credential. OTP verification accepts Bearer or the access cookie and never renews OTP. Explicit refresh requires Bearer and does not fall back to cookies. Authorization always takes precedence, even when malformed. Cookie authority always requires trusted Origin, including TOKEN output requested using an OTP cookie.

The request context combines DI with verified credential state and a request-local cookie-delivery value. Juniper FromContext projections provide only the service, identity or delivery dependency each resolver requests; resolvers never receive DI. Identity accessors fail safely for the wrong credential kind. Shared services remain permanent; response headers and identity stay request-local.

Delivery defaults to COOKIE. Represent delivery as a nullable GraphQL field with that default and reject an explicit null in Rust/Validify; this avoids Juniper 0.18 rejecting omitted non-null input defaults. ExportValidation marks the field non-null for browser submission, with the same Rust-owned default. Validate its Origin before Core effects. Code requests set the OTP access cookie and clear refresh only after mail admission succeeds. Confirmations set both cookies only after successful Core authentication and commit. COOKIE outputs contain timing metadata and null credential fields; TOKEN outputs contain credentials and leave browser cookies unchanged. Lifetime fields issuedAt, expiresAt, expiresInSeconds and throttleSeconds are decimal strings preserving Rust u64 precision; Portal converts bounded timing values to milliseconds for countdowns. Stage headers for Axum to attach; no input or token values enter logs. Server-side effects are never replayed automatically.

## Freshness, cookies and failures

User access preserves one primary scoped freshness lookup per request, including aliases. Fresh access reuses signed authority. Cookie requests may renew missing/expired/stale access with valid matching refresh authority before execution. Invalid signatures, wrong token kinds, revoked/foreign/ahead sessions cannot renew. Stale/expired Bearer access returns 401 and requires explicit refresh; no cookie fallback. Transient authorization/storage failures return 503 and preserve credentials.

Cookie trust uses exact AUTH_PUBLIC_ORIGIN. Secure mode requires explicit HTTPS. Empty origin in local nonsecure mode permits only loopback HTTP Origin matching Host; forwarded headers are untrusted. Cookies retain HttpOnly, SameSite=Lax, Path=/ and production Secure/__Host names without Domain. Expiration follows credential validity; Core CWTs stay within 3,800 bytes and serialized cookies within 4,096 bytes. Invalid cookie authentication may clear credentials; Origin/transient failures preserve them. Handler cookies override automatic renewal, so signout cannot reinstall revoked credentials.

All responses use Cache-Control: no-store. Bounded JSON/GraphQL parsing necessarily precedes choosing the credential policy on this shared endpoint; authentication still completes before protected execution. Invalid requests/schema/variables return 400, oversized bodies 413, unsupported content type 415. Pre-execution authentication failures retain HTTP 401/403/503 and WWW-Authenticate. Resolver business failures use GraphQL errors with safe extensions.code and extensions.status, including account conflict/not-found, throttling, incorrect/expired code and unavailable service. Never echo secrets or internal diagnostics. Portal handles GraphQL errors and partial data even on HTTP 200.

Keep limits of 65,536 body bytes, depth 16, 256 expanded fields, and 15,000 document tokens through settings.graphql; require positive values. No weighted list cost is claimed. Collection budgets, admission controls and Cedar business enforcement remain gates before management operations.

Verification uses mock-backed Core/HTTP tests for cookie/token login, wrong credential kinds, freshness/renewal, combined mutation denial before effects, refresh, revocation and caller isolation. Portal checks cover typed Genql selections, cancellation, retries and navigation. Do not start the backend or execute migrations during verification.
