# GraphQL HTTP transport

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Application API](https://github.com/Midwess/compallm/wiki/API-reference) → HTTP transport

## Endpoint and operations

Use one POST /api/graphql endpoint with a single JSON request: query, optional variables, and optional operationName. Application before_routes owns routing, middleware and body limits; endpoint.rs handles bounded JSON, generic execution constraints, Juniper execution and the response. GET, transport batches, subscriptions and a browser IDE remain disabled.

Authentication operations:

| GraphQL field | Credential policy | Result |
| --- | --- | --- |
| Query.authentication.session | Current user access, eligible cookie renewal | String session/user/organization IDs and organization name |
| Mutation.authentication.signupEmailRequest(input: EmailInput!) | Public | Email challenge lifetime; token only in TOKEN delivery |
| Mutation.authentication.signinEmailRequest(input: EmailInput!) | Public | Same challenge contract, requiring an existing active account |
| Mutation.authentication.signupEmailConfirm(input: EmailCodeInput!) | Verified encrypted OTP | Access/refresh lifetimes and optional token values |
| Mutation.authentication.signinEmailConfirm(input: EmailCodeInput!) | Verified encrypted OTP | Same credential result for an existing account |
| Mutation.authentication.sessionRefresh | Explicit refresh Bearer only | Both credentials and lifetimes; no cookie changes |
| Mutation.authentication.sessionRevoke | Current user access | Boolean acknowledgement; cookie-mode clears cookies after success |

Provider endpoints previously had documentation declarations but no mounted handlers. Their Rust GraphQL contracts remain available for generation; provider runtime operations, organization switching and OAuth remain separate work. The restoration is implemented. Mock-backed HTTP checks cover authentication; an opt-in live PostgreSQL check verifies the request-to-RLS bridge and clean pool reuse against an already-migrated database.

## Role and group operations

Queries use `organization.roles.get(id:)`, `organization.roles.list`,
`organization.groups.get(id:)`, and `organization.groups.list`. Each requires fresh
member authority and its corresponding `role.read` or `group.read` permission.
The active organization comes from verified access. Lists return arrays ordered by
ID; foreign or missing identities return null. Metadata reads never select or
return role policy source.
Role metadata includes a deterministic warm hex color derived from the role name;
it is computed rather than stored and changes when the name changes.

Mutations use `organization.roles.create(input: RoleCreateInput!)` and
`organization.groups.create(input: GroupCreateInput!)`. The role input contains
name, description, and canonical Cedar source. The group input contains name,
description, and an array of role IDs. Rust trims names, applies shared validation,
and checks Core permissions before writes. Returning creation metadata also
requires the corresponding read permission.

`role.create` allows publishing supported schema-valid policies even when their
grants exceed the creator's current authority. The server preserves source exactly,
rejects unlinked templates and unsupported row-security expressions before saving,
and binds subsequent enforcement to the member's active organization. Custom roles
never acquire the Owner marker.

Group creation requires `group.create`. Initial role links additionally require
`group.role.assign` with the actual group and role context, and `role.assign` for
each role. Roles must belong to the active organization; at most 32 distinct roles
can be linked. The group and its links commit together. New roles and groups have
no member assignments, so creation does not alter existing session authority.

Role creation returns ID, normalized name, and description. Group creation also
returns the initial role IDs. Duplicate names return safe `CONFLICT` errors with
status 409. Policy/schema/data-protection rejection returns `BAD_USER_INPUT` with
status 400; unavailable state returns status 503. Authentication and forbidden
errors retain the transport contract below.

Portal currently loads role and group summaries through generated selections;
editing, deletion, member assignment, policy-source inspection, and capability-aware
administration remain separate work.

## Response compression

The shared Axum server negotiates Brotli or gzip response compression through
`Accept-Encoding`, at compression level 4. The layer wraps API routes and Portal
routing, including the development Vite proxy and production static assets.
Responses without a supported encoding remain uncompressed. Eligible responses
include `Vary: Accept-Encoding`; existing content encodings are preserved.
The standard middleware predicate skips known bodies smaller than 32 bytes,
images, gRPC, and server-sent events.

GraphQL request and response documents remain JSON. Browsers advertise supported
encodings and decompress responses automatically, so Portal uses its existing
Genql client and `response.json()` without a decoding library. Status codes,
cookies, and cache policies retain their existing meaning.

## Request compression

`POST /api/graphql` accepts ordinary JSON and gzip-encoded JSON with
`Content-Type: application/json` and `Content-Encoding: gzip`. Decompression runs
before JSON extraction. The configured `settings.graphql.max_body_bytes` limit
applies independently to transferred and decompressed bytes; compressed content
cannot bypass the decoded-body limit. Malformed gzip returns 400, unsupported
encodings return 415, and oversized bodies return 413 before resolver effects.

Portal registers `/request-compression-sw.js` at root scope in secure contexts
(HTTPS or trusted localhost). After activation, the Service Worker intercepts
same-origin JSON POST requests to `/api/graphql`. Bodies of at least 16 KiB are
compressed with native `CompressionStream('gzip')` only when the result is
smaller. Inspection buffers at most 1 MiB; larger bodies pass through unchanged
and remain subject to server limits. Already encoded requests are untouched.

Portal keeps ordinary `fetch()` calls. Before worker control, after registration
failure, or without Service Worker/CompressionStream support, requests remain
uncompressed. Registration does not delay startup. Compression failure can fall
back only before sending; network failures and writes are never replayed. The
worker preserves request credentials and the abort signal, caches no requests or
responses, and never stores credentials. Installation activates the updated
worker immediately and claims existing clients without reloading the page.

## Credential selection and context

Shared Axum middleware is independent of GraphQL documents and operation names. The request context lazily parses standard Authorization/Cookie/Origin headers, verifies the requested credential and checks user-session freshness on first use. Concurrent callers share request-local successes and failures; public operations perform no credential verification. A supplied Authorization header takes precedence and never falls back to cookies. The middleware retains shared service/configuration dependencies between requests and enters a fresh request-scoped DbContext without a transaction. Authorization middleware attaches a lazy membership loader to that context before handler execution. Authentication uses a separate explicit trusted scope for credential verification, freshness, renewal and login/session mutations, restoring the restricted handler scope afterward. Public operations need no membership. See [database scope](https://github.com/Midwess/compallm/wiki/Authorization-row-security).

Each resolver declares its own requirement by reading the appropriate verified slot before Core effects. Public email-code requests require none; confirmation requires OTP; session identity/revocation require current user access; explicit refresh requires refresh Bearer authority. Cookie authority requires trusted Origin. Anonymous introspection needs no credential because protected fields enforce their own requirements. Adding a resolver does not require adding a middleware operation-name entry.

The HTTP endpoint parses the bounded JSON/GraphQL request and enforces one root mutation and one nested business operation, including aliases/fragments and skipped fields, before any business effects. Authentication allows one field under `authentication`; organization writes allow one domain and one operation. This execution constraint prevents combined auth changes from reusing request authority after signout. It does not choose a credential policy. Juniper validates the selected operation and variables before resolver execution.

Requesting current user access may renew eligible refresh authority. Replacement or invalid-credential clearing headers are applied only if a resolver consumes user authority; public code requests and OTP confirmation do not apply automatic user renewal cookies. Explicit resolver cookies take precedence. Per-request lazy initialization must preserve cancellation safety and never replay business effects.

The request context combines DI with verified credential state and a request-local cookie-delivery value. Juniper FromContext projections provide only the service, identity or delivery dependency each resolver requests; resolvers never receive DI. Identity accessors reject missing/wrong-kind authority and preserve verification failure codes. Shared services remain permanent; response headers and identity stay request-local.

Delivery defaults to COOKIE. Represent delivery as a nullable GraphQL field with that default and reject an explicit null in Rust/Validify; this avoids Juniper 0.18 rejecting omitted non-null input defaults. ExportValidation marks the field non-null for browser submission, with the same Rust-owned default. Validate its Origin before Core effects. Code requests set the OTP access cookie and clear refresh only after mail admission succeeds. Confirmations set both cookies only after successful Core authentication and commit. COOKIE outputs contain timing metadata and null credential fields; TOKEN outputs contain credentials and leave browser cookies unchanged. Lifetime fields issuedAt, expiresAt, expiresInSeconds and throttleSeconds are decimal strings preserving Rust u64 precision; Portal converts bounded timing values to milliseconds for countdowns. Stage headers for Axum to attach; no input or token values enter logs. Server-side effects are never replayed automatically.

## Freshness, cookies and failures

User access preserves one primary scoped freshness lookup per request, including aliases. Fresh access reuses signed authority. Cookie requests may renew missing/expired/stale access with valid matching refresh authority before execution. Invalid signatures, wrong token kinds, revoked/foreign/ahead sessions cannot renew. Stale/expired Bearer access produces an authentication error with status 401 and requires explicit refresh; no cookie fallback. Transient authorization/storage failures produce status 503 and preserve credentials.

Cookie trust uses exact AUTH_PUBLIC_ORIGIN. Secure mode requires explicit HTTPS. Empty origin in local nonsecure mode permits only loopback HTTP Origin matching Host; forwarded headers are untrusted. Cookies retain HttpOnly, SameSite=Lax, Path=/ and production Secure/__Host names without Domain. Expiration follows credential validity; Core CWTs stay within 3,800 bytes and serialized cookies within 4,096 bytes. Invalid cookie authentication may clear credentials; Origin/transient failures preserve them. Handler cookies override automatic renewal, so signout cannot reinstall revoked credentials.

All responses use Cache-Control: no-store. Invalid requests/schema/variables return 400, oversized bodies 413, unsupported content type 415. Resolver authentication and business failures use GraphQL execution errors on HTTP 200 with safe extensions.code and extensions.status, including 401 for missing/wrong-kind authority, 403 for Origin denial and 503 for unavailable verification. Ordinary HTTP endpoints may attach strict authentication middleware to reject with HTTP 401/403/503 before their handler. Never echo secrets or internal diagnostics. Portal already handles GraphQL execution errors and partial data on HTTP 200.

Keep limits of 65,536 body bytes, depth 16, 256 expanded fields, and 15,000 document tokens through settings.graphql; require positive values. No weighted list cost is claimed. Additional collection budgets and admission controls remain separate work. The role/group service checks and PostgreSQL row policies enforce the operations listed above.

Verification uses mock-backed Core/HTTP tests for cookie/token login, wrong credential kinds, freshness/renewal, combined mutation denial before effects, refresh, revocation and caller isolation. Portal checks cover typed Genql selections, cancellation, retries and navigation. The opt-in database suite also checks role/group creation and reads through HTTP, tenant isolation, duplicate names, unsupported policy rejection, and denial without writes. It uses an already-migrated database; CI supplies a disposable database and runs its migration step explicitly.
