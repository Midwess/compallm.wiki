# Versioned authorization sessions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Versioned sessions

## Contract and implementation

Accepted architecture: one authoritative session-version lookup per protected
request and automatic revalidation when permissions change. Version storage,
explicit AuthService invalidation, and coherent snapshot preparation are implemented.
Snapshot-bearing access issuance is implemented. Automatic invalidation callers
remain planned. The initial GraphQL session endpoint implements request freshness and stale-cookie renewal; explicit Bearer refresh remains pending. Cedar action/resource enforcement remains separate. Current runtime behavior is documented in
[browser sessions](https://github.com/Midwess/compallm/wiki/Login-session).

## Stored and signed state

Session owns session/user/organization IDs, revocation, and authorization_version:
Rust u32, initially 1. Both CWT types embed Session; never duplicate its version as
a separate claim. PostgreSQL uses BIGINT constrained to 1..4294967295, preserving
the full u32 range. Checked persistence conversions reject invalid storage values.
No generic timestamps or role/group revision counters are added.

Identity matching excludes version and display name. Refresh with an older version
can renew against current active storage; renewal copies the stored version without
incrementing or resetting it. Ordinary session updates never write a loaded version
back over concurrent invalidation. An access version ahead of storage is invalid.
Credentials missing the required version currently require signin again; do not
silently default legacy claims to 1. A future compatible rollout needs its own contract.

Access claims contain a required bounded snapshot derived from accepted Cedar and
current assignments. Refresh claims carry renewal authority only. Compressed access claims, construction bounds, and exact wire-size preflight are defined in
[policy snapshots](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot).
Never truncate authority or stamp old grants with a newer version.

## Explicit invalidation and coherent construction

AuthService::invalidate_permissions(organization_id, user_ids) atomically increments
all matching non-revoked session versions with one set-based UPDATE. Return the
affected count; duplicate users increment once and empty input returns 0. It joins
the current scoped connection/transaction without starting one. Errors propagate.
No application overflow check or automatic retirement workflow is added; the
existing database range constraint remains.

Future role/group services resolve affected users and commit authority changes and
invalidation together. Individual assignments affect every active session of that
member; shared roles/groups affect every directly or indirectly assigned member.
Account/organization disablement and membership removal revoke or invalidate their
sessions atomically. New sessions must not escape a concurrent disable/removal.
Organization switching must invalidate the previous scope. These callers remain
unimplemented; the helper alone does not guarantee system-wide invalidation.

Plan affected sets and validate outside write transactions. Group dependent writes
in the shortest transaction preserving correctness, with scoped constraints and
conditional operations guarding concurrent changes. Never hold it across HTTP,
email, Cedar processing, or signing for authority updates. Signup is a dependent
creation flow: local snapshot/signing failure rolls back its account and session
writes together. Prevent uncoordinated database grant writes.

For an existing session, one primary PostgreSQL statement reads the active session,
user, organization, membership, and all role/group assignments from a single MVCC
snapshot. The refresh workflow retains current Session and passes the loaded
membership to synchronous AuthService snapshot construction, which returns only
PolicySnapshot. Token issuance enforces encoded size. No transaction or lock is
started for renewal. A later commit can stale the complete pair; never replace only
its version. Refresh may join an existing caller transaction; delivery must await
commit. New-session/switch coordination
with future invalidation writers and compatible policy activation remain separate work.

```mermaid
sequenceDiagram
    participant Admin
    participant Core
    participant PG as PostgreSQL primary
    participant Request as Next protected request
    Admin->>Core: Change role, grant, or group assignment
    Core->>PG: Short transaction: write authority and increment affected sessions
    PG-->>Core: Commit
    Core-->>Admin: Change accepted
    Request->>PG: Read scoped session version and active state
    PG-->>Request: New version
    Request->>Core: Revalidate stale snapshot with valid renewal authority
    Core->>PG: Read coherent current grants and version
    PG-->>Core: Current authority
    Core-->>Request: Updated claims and authorization for original action
    Note over Core,Request: No old grants are stamped with a newer version
```

## Protected requests and renewal

After signature/type verification, one primary lookup matches session, user, and
organization, projecting only version and active/revocation state. No display-name
join, role traversal, lock, write, transaction, read replica, or cross-request
freshness cache belongs in this fast path. Missing/revoked/foreign state fails
closed; database failure is retriable and never permits token-only fallback.
AuthService::validate_access checks expiry and the current non-revoked session
version with one scoped primary query. Equal means reuse the signed snapshot;
ahead-of-storage, missing or revoked means reject. The GraphQL transport runs this only for
UserAccessToken, never to elevate refresh/OTP variants. No cross-request cache.
Session/authority database failures return 503 and preserve browser cookies.

Matching unexpired access uses its signed snapshot and real resource scope for
local Cedar evaluation. Reuse trusted context within the request and parsed policies
by complete content/schema. Internal workers need equivalent verified identity.

Mismatch rebuilds current authority before executing the original mutation at most
once. Disabled/removed identities cannot renew. Cookie mode uses a valid refresh
cookie and existing Origin/same-origin protections inside the original request,
then sets replacement cookies without browser refresh calls or interactive login.

Stale or expired bearer access returns 401 with WWW-Authenticate: Bearer
error="invalid_token" and an expiration message. Middleware does not rebuild bearer
claims, issue replacements, or fall back to cookies. The original handler does not
run. The client explicitly calls the explicit refresh operation using its valid refresh CWT
in Authorization: Bearer, receives accessToken/refreshToken and lifetime metadata
in JSON, then retries the original request. The endpoint accepts only the refresh
variant and requires an explicit Authorization header; cookie-only calls fail.
It uses the existing reusable-refresh lifecycle and returns no Set-Cookie headers.
A stale refresh version can renew after current active session/member validation;
forged, expired, revoked, foreign or removed credentials cannot renew.

Cookie renewal still requires matching refresh authority and trusted Origin (or
safe GET/HEAD with Sec-Fetch-Site same-origin). Handler cookie replacements take
priority. Fresh cookie access needs no refresh token. Invalid/legacy/malformed
access cannot trigger renewal; missing/expired cookie access uses the existing
refresh path. One stale cookie request performs one rebuild with no retries or
handler replay. Shared storm-coalescing remains future performance work.

Shared rebuild coalescing remains planned; preserve session scope, version,
lifetimes and delivery mode when introducing it. A change committed
before freshness lookup must affect that request. Already-authorized work can
finish; sensitive deferred external effects reauthorize before dispatch.

## Verification

Measure p50/p95/p99 overhead, throughput, query count, actual token bytes, cold/hot
Cedar checks, invalidation fan-out, rebuild bursts, and error behavior. Numeric
latency/throughput targets remain to be agreed; library benchmarks are insufficient.

Verify one freshness read on matching requests, cross-instance invalidation,
organization isolation, coherent version/grant pairing, revocation/disable/removal,
bearer expiration/manual refresh, automatic cookie renewal, and at-most-once effects.
Do not execute migrations during ordinary verification.
