![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Browser sessions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Browser sessions

A session records one successful signup or signin. Core authentication persists sessions, renews CWTs without database writes, and changes organization through a separate operation. Signup confirmation groups account, organization and first-session writes atomically;
invalid or oversized snapshot/token construction rolls them back. Signup/signin
confirmation supports cookie and JSON token delivery. Protected APIs accept access cookies or Bearer access tokens, with automatic cookie renewal. Signout is implemented; OAuth remains planned. The [login ADR](https://github.com/Midwess/compallm/wiki/Login) explains the decisions behind this flow.

## Accepted authorization integration

The [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
and [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions)
require one authoritative session-version lookup on protected access requests and
server-side permission revalidation on mismatch. Custom roles and groups are in
scope. Middleware session freshness and stale-token renewal are implemented;
Cedar permission enforcement remains planned. Stale bearer access returns 401;
clients refresh explicitly. Cookie renewal stays inside the request.

## What a session represents

Session::new(user_id, organization_id, organization_name) asynchronously generates
its own distributed ID; callers do not allocate it. PostgreSQL rehydration preserves
the stored ID. A second login creates another session; refreshing credentials keeps the same session. Each record identifies its organization, owner, and revocation state. Expiry comes from the signed CWT; normal refresh does not write an activity timestamp or expiry to the database. No creation or update timestamp is stored, so sessions do not provide login-time history.

Device information is optional. A browser description or user-provided label may eventually help recognize a session, but neither proves which physical device or person is using it. Authentication does not require device fingerprinting.

Both token types embed the same Session struct, including its required u32
authorization_version (initially 1). Renewal copies the current database version
without incrementing it; version mismatch is not part of identity matching.
Credentials missing this required field require signin again. Middleware checks session freshness and renews stale claims. Cedar enforcement
remains planned.

Both token types embed the same Session struct. Session owns its ID, organization ID and name, user ID, and revocation state; these fields are not repeated at the token level. Access claims require a policy_snapshot containing merged Cedar and role/group relationships. Refresh claims contain no snapshot. Authentication tokens use short Serde keys and a authenticated, versioned compression wrapper. Earlier token-key formats are not accepted; coordinated deployment requires users to sign in again. A signed snapshot does not replace the database record: refresh and organization switching load the current session to enforce revocation and organization changes. The complete CWT is not stored. Every lookup, renewal, and revocation uses the organization and user together, supported by a compound organization/user index.

The PostgreSQL session lookup joins the organization to hydrate its current name without storing a duplicate name column in `user_sessions`. Membership queries return the organization with its member record for login, renewal, and switching. Organization names are display metadata: they do not participate in session identity matching or conditional update guards. Tokens without the required name field require signin again.

Repository lookups accept the token's Session instance directly and match its ID, organization, and owner. Validation compares those identity fields against the current record and rejects revoked sessions. No separate session-reference type is needed. The session schema and CWT payload omit generic creation/update timestamps and separate refresh credential identifiers.

## Read-only renewal

Normal refresh validates the signed CWT, loads its organization/user-scoped session, rejects revocation or an organization mismatch, and checks the active user and current membership. It issues new CWTs for the same session and organization, with a new 30-day refresh expiry.

There is no database update, credential consumption, automatic revocation, or transaction started by renewal. It can run inside an existing transaction. Expired CWTs are already invalid and do not require revoking the session.

Previously issued refresh CWTs in the current compressed format remain usable until their own expiry. Each valid renewal starts another 30-day CWT lifetime, so continued use can extend beyond 30 days from the original login without a fixed database deadline. A holder, including someone with a copied CWT, can keep renewing before expiry until explicit revocation or a session change.

## Protected API requests

Public signup/signin code-request routes require no credentials. Their confirmation routes require an email-OTP access token from cookie or Bearer. Middleware verifies the selected credential and inserts its concrete type as a request extension: `UserAccessToken`, `RefreshToken`, or decrypted `EmailOtpAccessToken`. Handlers declare `RequireToken<T>` to require exactly that type; an absent type returns 401. Raw request access uses `extensions().get::<T>()`. User-token extraction exposes organization/role guards returning 403. A route on the authenticated router must explicitly require the token type appropriate for its operation. `GET /api/auth/me` returns session ID, user ID, organization ID, `organizationName`, without a legacy role label or credentials. It returns the organization name snapshot from verified claims after middleware
performs one scoped session-version lookup. Organization renames and membership changes become visible on renewal or a new login; organization switching issues the target organization name.

```rust
async fn handler(RequireToken(token): RequireToken<UserAccessToken>) {
    // A verified user access token is present; refresh/OTP tokens cannot satisfy this.
}
```

The concrete token is also available through `request.extensions().get::<UserAccessToken>()`. Middleware replaces token extensions on each request so the selected Bearer/cookie identity cannot inherit another credential type from an earlier layer.

An explicit Authorization header takes precedence over cookies. Require one signed, unexpired Bearer token; malformed, expired, or duplicate credentials return 401 without cookie fallback or renewal. Only its actual verified type is inserted. A refresh or OTP token cannot satisfy `RequireToken<UserAccessToken>`. Refresh extraction verifies the signed claims, not current database state; renewal and switching still use Core's session checks. OTP extraction verifies the encrypted challenge, not email ownership; confirmation must still match the emailed code. Confirmation handlers require `RequireToken<EmailOtpAccessToken>` and pass the verified claims to Core; JSON contains only the code and delivery selection. Token values in the JSON body are rejected.

User access is signature-verified and checked against the primary session version
once per request. Matching versions reuse signed claims. Stale cookie access uses
a valid matching refresh cookie to rebuild current claims with Origin protection.
Stale bearer access returns the expired-token response (401); clients call
POST /api/auth/refresh with their refresh CWT in Authorization: Bearer, update
both tokens from JSON and retry. This endpoint accepts no cookie-only credentials,
returns lifetime metadata, and never sets cookies. If access is missing or expired, validate the refresh cookie through Core, use the new access claims for the current request, and set both replacement cookies on the response. The access cookie may contain a user or email-OTP access token; middleware inserts the actual verified type. An OTP access cookie needs no refresh token, never grants user access, and is not renewed. Invalid signatures, refresh tokens in the access-cookie slot, or ambiguous access cookies are rejected. With valid cookie access, a valid refresh cookie is also inserted as `RefreshToken` only when it matches that access token's session. Invalid or unrelated refresh cookies do not affect valid access, but cannot satisfy refresh extraction. After automatic renewal, both new token types are inserted. Bearer mode never adds cookie credentials. Refresh performs the existing database session/user/membership checks without a write. Cookie-mode authentication failures clear both cookies, except temporary
session/authority storage failures: these return 503 and preserve credentials. Bearer-mode errors leave browser cookies untouched. Failed renewal does not revoke sessions.

Cookie-authenticated mutations require an allowed Origin. Automatic renewal also requires an allowed Origin, or, for safe GET/HEAD requests without Origin, the browser's `Sec-Fetch-Site: same-origin`. This supports ordinary same-origin GET fetches without allowing cross-site requests to renew cookies. Bearer-only authentication does not use ambient cookies and does not require browser Origin validation. Protected responses use `Cache-Control: no-store`; 401 responses advertise Bearer authentication. Frontend assets and public routes never trigger automatic renewal.

## Organization switching

Switching is a separate operation. Verify the current refresh credential and target membership, change the session organization, save conditionally, and return both replacement tokens after commit. Signin selects the lowest-ID active organization membership, independent of roles. Refresh tokens for a different organization are rejected; already-issued access CWTs retain the short-expiry limitation described below.

Old-organization credentials no longer resolve the moved session. Switching to the same organization preserves existing tokens. Switching A → B → A allows unexpired tokens for A again. Conditional saves reject a switch when the stored organization or revocation state no longer matches the loaded state; a losing request is rejected without revoking the winner.

Ordinary renewal never changes organizations. It uses the current role when issuing an access CWT.

## Logout and revocation

POST `/api/auth/signout` requires a user access token, revokes its organization/user-scoped session, and clears both authentication cookies for cookie requests. Core revocation is idempotent; a repeated HTTP signout with the revoked session
fails middleware freshness validation with 401. Cookie requests require a trusted Origin. Bearer requests revoke only the selected session and leave browser cookies unchanged. Other login sessions remain independent. Persistence failures return an error rather than claiming success.

Every user access request checks the primary session version. Revoked sessions
are rejected; stale permission snapshots are rebuilt before handling. Failed renewal or switching does not automatically revoke a session, and invalid signatures or expired CWTs never authorize changes.

## Credential size

Core caps assembled CWTs at 3,800 bytes for both delivery modes and rejects larger
input before decoding. Cookie delivery also rejects a serialized Set-Cookie value
over 4,096 bytes, counting name/value/attributes. Limits apply to OTP and refresh
credentials too. Nothing is truncated or split. Snapshot transport and its preflight
are defined in [policy snapshots](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot);
access issuance includes the snapshot, with no compatibility role label.
Authentication token variants use the versioned compression described in the snapshot contract; the final signed token must still fit the budget.

## Credential delivery

Signup/signin code requests and confirmation each accept optional `delivery` in JSON, defaulting to `cookie`. Confirmation requires the OTP access cookie or Bearer challenge. Code requests deliver the OTP access token only after email admission succeeds. Confirmation delivers user credentials only after Core authentication succeeds and the session commits. The mode is never stored in Session or CWT claims.

- `cookie`: return lifetime metadata with no token values. A code request sets a ten-minute OTP access cookie and clears the refresh cookie; confirmation replaces it with a user access cookie and sets the refresh cookie. Starting a new cookie login replaces any current browser credentials but does not revoke the previous database session.
- `token`: code requests return `{ "token": "…" }`; confirmation returns `{ "accessToken": "…", "refreshToken": "…" }`. Neither sets cookies. This does not clear an existing browser session.

Both require JSON input. Cookie delivery at either step requires an allowed Origin; token mode does not rely on browser cookies. Protected API middleware reads these cookies and renews them automatically when needed.

| Cookie | Expiry | Production attributes |
| --- | --- | --- |
| `__Host-access` | 30 minutes (configured access lifetime) | `HttpOnly; Secure; SameSite=Lax; Path=/` |
| `__Host-refresh` | 30 days, renewed after successful refresh | `HttpOnly; Secure; SameSite=Lax; Path=/` |

Production requires HTTPS, no `Domain` attribute, and matching cookie and credential expiries. `AUTH_COOKIE_SECURE` defaults to true in production and false in development/tests. Nonsecure local cookies use `compallm-access` and `compallm-refresh` names. `AUTH_PUBLIC_ORIGIN` sets the exact browser origin, including scheme and port, and is required for cookie confirmation in production. No forwarded headers determine cookie security or the allowed origin.

With an empty configured origin in nonsecure local development, only a loopback HTTP Origin matching the request Host is accepted, supporting Hero's selected port. Missing, opaque, or untrusted origins receive 403 before authentication or persistence.

State-changing browser requests, including login confirmation, refresh, and logout, must pass Origin validation. Keep GET free of mutations. `SameSite=Lax` supplements CSRF protection; OAuth callbacks require request binding, including state validation.

HttpOnly blocks cookie reads, but injected scripts can still make requests. Safe rendering and a Content Security Policy remain necessary. Keep credentials out of browser storage and logs, and prevent caching of private identity or credential-setting responses.

## Session retention

Refresh requires a signed token with an embedded session. Renewal records no activity timestamp, so cleanup requires a separate retention policy that remains unresolved.

See [Email](https://github.com/Midwess/compallm/wiki/Login-email), [GitHub](https://github.com/Midwess/compallm/wiki/Login-github), and [GitLab](https://github.com/Midwess/compallm/wiki/Login-gitlab) for login-method details.


## Token lifetime responses

Every explicit token-issuing response includes timing metadata for either
delivery mode. OTP requests return `lifetime`; confirmation returns
`accessLifetime` and `refreshLifetime`. Each contains `issuedAt` and `expiresAt`
(Unix seconds) and `expiresInSeconds` (remaining whole seconds when the response
is prepared), plus `throttleSeconds` (minimum client wait before requesting
another token). OTP responses set `throttleSeconds` to 30; access and refresh
token metadata defaults to 0. Expiry is unchanged by this throttle. Values come from the issued token's validity, not a second client
constant. Cookie delivery omits credentials only, retaining the metadata.
Automatic cookie renewal on an unrelated protected endpoint preserves that
endpoint's response contract; its browser cookies retain their expiry settings.

The portal uses `lifetime.throttleSeconds` for its resend countdown, independently
of OTP expiry.
It computes remaining time from a deadline rather than decrementing a counter,
so background-tab throttling does not extend the wait. Resend is disabled while
throttle time remains; the SMTP recipient throttle is an independent server rule.
Pending SMTP delivery or configured server cooldowns can still reject a resend;
metadata does not guarantee admission. A new
successful challenge replaces the deadline. Failed sends preserve it. Leaving
authentication or completing verification disposes the timer. Credentials and
OTP validity state remain in memory and never enter the URL.
