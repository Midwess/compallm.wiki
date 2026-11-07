![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Login: ADR

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login)

Implementation: Partial. Core sessions, read-only renewal, organization switching, cookie/JSON delivery, and protected API middleware are implemented. Signout is implemented; OAuth remains planned.

## Planned authorization

The accepted [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
implements session-version validation and automatic stale-token renewal in
middleware. Cedar action/resource enforcement remains planned.

## Requirements

Browser login keeps reusable credentials out of JavaScript, supports session revocation, and preserves organization scope.

Users authenticate without passwords through [email codes](https://github.com/Midwess/compallm/wiki/Login-email), [GitHub](https://github.com/Midwess/compallm/wiki/Login-github), or [GitLab](https://github.com/Midwess/compallm/wiki/Login-gitlab). Email accepts any valid domain; OAuth requires a verified provider email. Returning with an already-linked provider account must identify the same user.

Signup creates a user and personal organization atomically. Signin loads an existing active user. Neither action grants membership in another organization. Sessions must remain renewable until 30 days pass without a successful refresh.

## Decision and rationale

Default to short-lived access JWTs and renewable refresh JWTs in secure HttpOnly cookies. Each signup/signin step accepts `delivery: "cookie" | "token"`: cookie mode omits token values from JSON; token mode returns them and sets no cookies. Delivery is an HTTP concern, never a Core property or JWT claim. Vite and Axum share one origin, so the browser sends cookies without exposing their values to frontend code.

Token-issuing responses include expiry and `throttleSeconds`: 30 for OTP and 0
for access/refresh tokens. The portal uses this throttle for resend independently
of SMTP admission. See [token lifetime responses](https://github.com/Midwess/compallm/wiki/Login-session#token-lifetime-responses).

Each session belongs to an organization and user. Both JWT types embed Session directly: its ID, organization ID and name, user ID, and revocation state. Access JWTs also carry the compatibility membership role and required compact
policy_snapshot; refresh JWTs never carry Cedar source. Oversized credentials fail
explicitly, including current full Owner/Admin defaults under the plain-token budget. Lookups and validation use Session directly. Every session operation checks organization and user together. Store the session, not the complete JWT; no separate refresh credential identifier is needed. Device information is optional.

HttpOnly cookies keep credential values out of frontend JavaScript. Database-backed sessions support refresh revocation and organization switching.

Cookies do not prevent injected scripts from making requests. The design still requires HTTPS, secure cookie attributes, Origin checks against CSRF, safe rendering, and a Content Security Policy.

## Login flow

This chart describes the target design. A verification challenge cannot authorize normal API requests.

```mermaid
flowchart TD
    subgraph Identity["Verify identity"]
        Method{"Login method"}
        Method -->|Email| Email["Check challenge and emailed code"]
        Method -->|GitHub or GitLab| OAuth["Validate callback and verified provider email"]
    end
    Email --> Verified{"Verification succeeds?"}
    OAuth --> Verified
    Verified -->|No| Reject["Reject without a session"]
    Verified -->|Yes| Intent{"Signup or signin?"}
    subgraph Account["Resolve account and workspace"]
        Intent -->|Signup| Register["Create user and personal organization atomically"]
        Intent -->|Signin| Existing["Load active user"]
        Register --> Org["Validate active owner or admin membership"]
        Existing --> Org
    end
    Org --> Record["Record login in user_sessions"]
    Record --> Issue["Commit and set both cookies"]
```

Signin checks canonical email before sending a code and rejects unknown accounts with a signup link; confirmation rechecks the active user. Signup checks canonical email before sending a code: existing accounts receive 409 with a signin suggestion, with no email or new token. Confirmation still enforces uniqueness to handle concurrent signup. Signin starts in an active owner/admin organization; later switching may select an organization where the user is a member.

## Renewal and logout

```mermaid
flowchart TD
    AccessExpired["Access token expires"] --> Refresh["Request normal refresh"]
    Refresh --> Valid{"JWT, session, user, and membership valid?"}
    Valid -->|No| Deny["Reject; no database change"]
    Valid -->|Yes| Renew["Issue renewed JWTs; keep organization"]
    Switch["Request organization switch"] --> Target{"Target membership valid?"}
    Target -->|No| Deny
    Target -->|Yes| Save["Save new organization"]
    Save --> NewTokens["Return tokens for the updated session after commit"]
    Logout["Logout or administrative revocation"] --> Revoke["Revoke the session"]
```

Refresh preserves the session without database writes and issues another 30-day refresh JWT. Earlier credentials remain usable until expiry; revoked sessions cannot renew.

Switching validates target membership, saves the organization, and issues both tokens after commit. Other-organization refresh tokens fail validation; returning to an earlier organization accepts its unexpired tokens again. Logout revokes the session and clears cookies.

Every user access request checks its scoped session version. Revoked sessions
fail immediately; stale authority is rebuilt before the handler. Cookie renewal
uses matching refresh authority; stale bearer access returns 401 and requires an
explicit POST /api/auth/refresh with a valid refresh token.

## Responsibilities and compatibility

Axum owns cookies and browser request protections; Core owns authentication and membership rules and uses the shared Utils email validator; PostgreSQL owns session persistence and conditional updates. Protected API middleware selects explicit Bearer credentials before cookies, verifies token claims, and inserts verified token structs as separate typed request extensions. Invalid Bearer credentials never fall back to cookies. Cookie renewal handles missing, expired or stale access; handlers retain existing
resource/compatibility-role guards. Cedar enforcement is separate.

The session owns validation, renewal, organization switching, and revocation behavior. Its organization name is a display snapshot, excluded from identity and concurrency comparisons. Current-user responses read verified access claims without querying organizations. Login, renewal, and switching load the organization name through membership queries; renames become visible in newly issued tokens. Persistence provides create, find, and conditional update; saving stale state cannot undo revocation or overwrite a concurrent organization change.

Signup creates the user, personal organization, and first session atomically. JWT validity controls the inactivity window; the database stores identity, scope, and revocation.

Clients expecting JSON credentials must explicitly request token delivery. Tokens missing the required session organization name require signin again.

## Unresolved before implementation

Authentication controllers own scoped in-memory state. The portal uses generated
cookie-delivery APIs and verifies `/api/auth/me` after confirmation before opening
the organization workspace. See [authentication integration](https://github.com/Midwess/compallm/wiki/Login-interface).

- Which operations require immediate access-token revocation; the current access lifetime is 30 minutes.
- Cross-provider account linking and which login methods ship first.
- The [email-code expiry and reuse discrepancy](https://github.com/Midwess/compallm/wiki/Login-email).

[Browser sessions](https://github.com/Midwess/compallm/wiki/Login-session) defines the session record, lifecycle, and cookie protections. [Organization](https://github.com/Midwess/compallm/wiki/Organization) owns workspace membership policy.
