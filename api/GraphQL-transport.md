# GraphQL HTTP transport

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Application API](https://github.com/Midwess/compallm/wiki/API-reference) → HTTP transport

## Endpoint and initial scope

Serve GraphQL at `POST /api/graphql` on the same origin as Portal. Register the route explicitly in the application `before_routes` hook, before the `/api` not-found fallback and frontend serving. DI supplies the schema and authentication middleware separately; the GraphQL module owns no router or Transport wrapper. The HTTP entry point at `graphql/endpoint.rs` receives the shared Juniper schema as state and the existing DI reference as an extension. This composition is implemented. Unsupported HTTP methods are rejected. Accept one JSON GraphQL request with `query`, optional `variables`, and optional `operationName`; transport batches, GET, subscriptions, and an embedded browser IDE are not enabled in this increment.

The initial schema exposes only the authenticated identity query:

```graphql
query CurrentSession {
  session { id userId organizationId organizationName }
}
```

The query returns verified access-session claims with string IDs and no credentials, Cedar source, or permission-version internals. It is a personal session capability independent of organization roles. It performs no user/organization hydration query. Introspection uses the same authenticated endpoint. Mutation roots and management operations remain absent until their credential and Core authorization contracts are implemented.

## Request context and freshness

One shared schema and reusable Core AuthService serve requests. Attach shared Axum session-authentication middleware to the protected POST route using `from_fn_with_state`. GraphQL uses standard Authorization, Cookie, and Origin headers. Middleware owns credential verification, freshness, renewal, response cookies, and no-store policy; it wraps the downstream handler in the existing scoped DbContext without opening a transaction. It inserts a verified-access extension whose value can only be constructed by the authentication boundary. The GraphQL handler extracts that extension and combines it with the existing DI reference in a request-local Juniper context; it does not invoke authentication. Other protected HTTP handlers can use the same middleware. Public authentication operations need their own credential policy before joining this endpoint. Nested/aliased session fields reuse that context; matching access performs one primary scoped session-version lookup per request.

An explicit Authorization header selects Bearer mode, even when malformed. Require one valid user access CWT. Missing, revoked, foreign, invalid, refresh/OTP, or ahead-of-storage access fails before execution. Stale or expired Bearer access returns 401 with `WWW-Authenticate: Bearer error="invalid_token"`; it cannot renew or fall back to cookies. Explicit Bearer refresh remains a separate future operation.

Cookie mode requires trusted Origin for this POST endpoint. Use `AUTH_PUBLIC_ORIGIN` for exact comparison. Secure cookie mode requires an explicit HTTPS public origin. Nonsecure local development may use an empty configured origin only for a loopback HTTP Origin whose authority matches Host; forwarded headers do not determine trust.

Fresh cookie access requires no refresh credential. Missing/expired access or a stale version may renew through valid refresh authority before query execution. A stale access/refresh pair must identify the same session, user, and organization. Malformed, wrong-kind, invalid-signature, revoked, or ahead-of-storage access does not trigger renewal. Rebuild permissions once through Core and attach replacement HttpOnly cookies to the original response; never replay an executed operation.

Production names are `__Host-access` and `__Host-refresh`, with Secure, HttpOnly, SameSite=Lax, Path=/, and no Domain. Nonsecure local names are `compallm-access` and `compallm-refresh`. Expiration follows issued token validity; serialized cookies stay within 4,096 bytes. Authentication failures in cookie mode clear invalid credentials; Origin rejection and temporary state failures preserve them. Bearer mode never changes cookies.

## Responses and bounded work

Return GraphQL response JSON with `Cache-Control: no-store`. Authentication is an HTTP 401 before execution; untrusted Origin is 403; temporary session/authority storage failure is 503. Preserve cookies on transient errors and never fall back to token-only authorization. Use safe machine codes and static messages; submitted credentials and internal diagnostics are not echoed.

Authentication runs before protected-handler body extraction, so invalid credentials are rejected even when the body is malformed. After successful authentication, malformed JSON/GraphQL and schema-validation failures return 400, oversized bodies 413, and unsupported content types retain their HTTP rejection status. Resolver errors use GraphQL execution semantics. Credential-size failures remain explicit. No business mutation exists in this initial schema.

Initial configurable safeguards are a 65,536-byte JSON body, Juniper document depth 16, 256 expanded fields per operation, and 15,000 document tokens. Configure them through `settings.graphql.max_body_bytes`, `max_depth`, `max_fields`, and `max_tokens`; require positive values. The old max_complexity key is replaced by max_fields and is rejected if supplied. Juniper depth bounds selection sets, fragment nesting, input values, and list types; expanded-field counting includes repeated fragment spreads. The field cap is not weighted list-aware complexity. These constrain the small initial schema and are not measured throughput/latency budgets. Review list-aware cost, rate limits, deadlines, and subscription renewal before exposing wider operations.

The initial endpoint and session query are implemented. Mock-backed Core/HTTP tests cover fresh/revoked/wrong-kind credentials, one freshness read despite aliases, stale Bearer rejection, scoped cookie renewal, transient failure without cookie loss, and no database writes during renewal. Application startup and migration execution are excluded from verification.

Shared Axum authentication middleware is implemented. Mock-backed tests cover the GraphQL authentication and renewal paths and the same boundary on a non-GraphQL handler, including revoked-request rejection before handler execution.

The endpoint uses Juniper and retains single JSON POST requests, authentication before body extraction, GraphQL 400 request errors and 200 execution responses, and all middleware credential/cookie behavior.
