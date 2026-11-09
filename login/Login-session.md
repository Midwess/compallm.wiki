![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Browser sessions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Login](https://github.com/Midwess/compallm/wiki/Login) → Browser sessions

A session records one successful signup or signin. Core authentication persists sessions, renews CWTs without database writes, and changes organization through a separate operation. Signup confirmation groups account, organization and first-session writes atomically;
invalid or oversized snapshot/token construction rolls them back. Core signout is implemented; OAuth remains planned. The initial GraphQL session endpoint implements protected access checks and automatic cookie renewal. Public email login, signout and explicit Bearer refresh are restored; switching remains pending. The [login ADR](https://github.com/Midwess/compallm/wiki/Login) explains the decisions behind this flow.

## Accepted authorization integration

The [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
and [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions)
require one authoritative session-version lookup on protected access requests and
server-side permission revalidation on mismatch. Custom roles and groups are in
scope. Core freshness checks and initial GraphQL request renewal are implemented;
Cedar permission enforcement remains planned. Stale bearer access produces an authentication failure with status 401;
clients refresh explicitly. Cookie renewal stays inside the request.

## What a session represents

Session::new(user_id, organization_id, organization_name) asynchronously generates
its own distributed ID; callers do not allocate it. PostgreSQL rehydration preserves
the stored ID. A second login creates another session; refreshing credentials keeps the same session. Each record identifies its organization, owner, and revocation state. Expiry comes from the signed CWT; normal refresh does not write an activity timestamp or expiry to the database. No creation or update timestamp is stored, so sessions do not provide login-time history.

Device information is optional. A browser description or user-provided label may eventually help recognize a session, but neither proves which physical device or person is using it. Authentication does not require device fingerprinting.

Both token types embed the same Session struct, including its required u32
authorization_version (initially 1). Renewal copies the current database version
without incrementing it; version mismatch is not part of identity matching.
Credentials missing this required field require signin again. The GraphQL transport checks session freshness and renews eligible stale cookie claims. Cedar enforcement
remains planned.

Both token types embed the same Session struct. Session owns its ID, organization ID and name, user ID, and revocation state; these fields are not repeated at the token level. Access claims require a policy_snapshot containing merged Cedar and role/group relationships. Refresh claims contain no snapshot. Authentication tokens use short Serde keys and a authenticated, versioned compression wrapper. Earlier token-key formats are not accepted; coordinated deployment requires users to sign in again. A signed snapshot does not replace the database record: refresh and organization switching load the current session to enforce revocation and organization changes. The complete CWT is not stored. Every lookup, renewal, and revocation uses the organization and user together, supported by a compound organization/user index.

The PostgreSQL session lookup joins the organization to hydrate its current name without storing a duplicate name column in `user_sessions`. Membership queries return the organization with its member record for login, renewal, and switching. Organization names are display metadata: they do not participate in session identity matching or conditional update guards. Tokens without the required name field require signin again.

Repository lookups accept the token's Session instance directly and match its ID, organization, and owner. Validation compares those identity fields against the current record and rejects revoked sessions. No separate session-reference type is needed. The session schema and CWT payload omit generic creation/update timestamps and separate refresh credential identifiers.

## Read-only renewal

Normal refresh validates the signed CWT, loads its organization/user-scoped session, rejects revocation or an organization mismatch, and checks the active user and current membership. It issues new CWTs for the same session and organization, with a new 30-day refresh expiry.

There is no database update, credential consumption, automatic revocation, or transaction started by renewal. It can run inside an existing transaction. Expired CWTs are already invalid and do not require revoking the session.

Previously issued refresh CWTs in the current compressed format remain usable until their own expiry. Each valid renewal starts another 30-day CWT lifetime, so continued use can extend beyond 30 days from the original login without a fixed database deadline. A holder, including someone with a copied CWT, can keep renewing before expiry until explicit revocation or a session change.

## Protected request contract

The initial `POST /api/graphql` session query implements protected request integration. Public email login and explicit Bearer refresh require their own verified credential slots in the resolver. Public email-code requests, encrypted OTP confirmation, user access, and explicit refresh require distinct credential kinds. Only verified access can authorize protected operations. Bearer credentials take precedence and never fall back to cookies. Cookie renewal requires matching refresh authority and trusted Origin. The request checks primary session freshness before protected business effects, reuses matching signed snapshots, and rebuilds stale authority only with valid renewal credentials.

The transport preserves revocation, tenant isolation, no-store responses, safe errors, stale Bearer rejection, and automatic cookie renewal before execution. Authentication mutations share this endpoint and permit only one root action per operation; no business write is automatically replayed. Core authentication/session methods remain implemented. See [GraphQL transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport).

## Organization switching

Switching is a separate operation. Verify the current refresh credential and target membership, change the session organization, save conditionally, and return both replacement tokens after commit. Signin selects the lowest-ID active organization membership, independent of roles. Refresh tokens for a different organization are rejected; already-issued access CWTs retain the short-expiry limitation described below.

Old-organization credentials no longer resolve the moved session. Switching to the same organization preserves existing tokens. Switching A → B → A allows unexpired tokens for A again. Conditional saves reject a switch when the stored organization or revocation state no longer matches the loaded state; a losing request is rejected without revoking the winner.

Ordinary renewal never changes organizations. It uses the current role when issuing an access CWT.

## Logout and revocation

The signout operation requires a user access token, revokes its organization/user-scoped session, and clears both authentication cookies for cookie requests. Core revocation is idempotent; a repeated HTTP signout with the revoked session
fails the resolver credential check with a GraphQL error carrying status 401. Cookie requests require a trusted Origin. Bearer requests revoke only the selected session and leave browser cookies unchanged. Other login sessions remain independent. Persistence failures return an error rather than claiming success.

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

Login delivery below is implemented by the authentication mutations. Cookie settings and renewal are already wired to the initial GraphQL session endpoint.

Signup/signin code requests and confirmation each accept optional `delivery` in JSON, defaulting to `COOKIE`. Confirmation requires the OTP access cookie or Bearer challenge. Code requests deliver the OTP access token only after email admission succeeds. Confirmation delivers user credentials only after Core authentication succeeds and the session commits. The mode is never stored in Session or CWT claims.

- `COOKIE`: return lifetime metadata with no token values. A code request sets a ten-minute OTP access cookie and clears the refresh cookie; confirmation replaces it with a user access cookie and sets the refresh cookie. Starting a new cookie login replaces any current browser credentials but does not revoke the previous database session.
- `TOKEN`: code requests return `{ "token": "…" }`; confirmation returns `{ "accessToken": "…", "refreshToken": "…" }`. Neither sets cookies. This does not clear an existing browser session.

Both require JSON input. Cookie delivery at either step requires an allowed Origin; token mode does not rely on browser cookies. Protected API middleware reads these cookies and renews them automatically when needed.

| Cookie | Expiry | Production attributes |
| --- | --- | --- |
| `__Host-access` | 30 minutes (configured access lifetime) | `HttpOnly; Secure; SameSite=Lax; Path=/` |
| `__Host-refresh` | 30 days, renewed after successful refresh | `HttpOnly; Secure; SameSite=Lax; Path=/` |

Production requires HTTPS, no `Domain` attribute, and matching cookie and credential expiries. `AUTH_COOKIE_SECURE` defaults to true in production and false in development/tests. Nonsecure local cookies use `compallm-access` and `compallm-refresh` names. `AUTH_PUBLIC_ORIGIN` sets the exact browser origin, including scheme and port, and is required for cookie confirmation in production. No forwarded headers determine cookie security or the allowed origin.

With an empty configured origin in nonsecure local development, only a loopback HTTP Origin matching the request Host is accepted, supporting Hero's selected port. Cookie-authorized resolvers reject missing, opaque or untrusted origins with a GraphQL error carrying status 403 before persistence. Public TOKEN delivery does not use cookie authority.

State-changing browser requests, including login confirmation, refresh, and logout, must pass Origin validation. Keep GET free of mutations. `SameSite=Lax` supplements CSRF protection; OAuth callbacks require request binding, including state validation.

HttpOnly blocks cookie reads, but injected scripts can still make requests. Safe rendering and a Content Security Policy remain necessary. Keep credentials out of browser storage and logs, and prevent caching of private identity or credential-setting responses.

## Session retention

Refresh requires a signed token with an embedded session. Renewal records no activity timestamp, so cleanup requires a separate retention policy that remains unresolved.

See [Email](https://github.com/Midwess/compallm/wiki/Login-email), [GitHub](https://github.com/Midwess/compallm/wiki/Login-github), and [GitLab](https://github.com/Midwess/compallm/wiki/Login-gitlab) for login-method details.


## Token lifetime responses

Every explicit token-issuing response includes timing metadata for either
delivery mode. OTP requests return `lifetime`; confirmation returns
`accessLifetime` and `refreshLifetime`. Each contains `issuedAt` and `expiresAt`
(Unix seconds encoded as exact decimal strings) and `expiresInSeconds` (remaining whole seconds when the response
is prepared), plus `throttleSeconds` (minimum client wait before requesting
another token). OTP responses set `throttleSeconds` to 30; access and refresh
token metadata defaults to 0. Expiry is unchanged by this throttle. Values come from the issued token's validity, not a second client
constant. Cookie delivery omits credentials only, retaining the metadata.
Automatic cookie renewal on an unrelated protected endpoint preserves that
endpoint's response contract; its browser cookies retain their expiry settings.

GraphQL encodes every lifetime field as a decimal string to preserve Rust u64 precision.

The portal uses `lifetime.throttleSeconds` for its resend countdown, independently
of OTP expiry.
It computes remaining time from a deadline rather than decrementing a counter,
so background-tab throttling does not extend the wait. Resend is disabled while
throttle time remains; the SMTP recipient throttle is an independent server rule.
Pending SMTP delivery or configured server cooldowns can still reject a resend;
metadata does not guarantee admission. A new
successful challenge replaces the deadline. Failed sends preserve it. Leaving
authentication or completing verification disposes the timer. Credentials and OTP codes remain in memory and never enter the URL; confirmation routes may retain non-secret email and timing hints.
