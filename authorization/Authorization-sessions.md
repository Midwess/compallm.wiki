# Versioned authorization sessions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Permissions and authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Versioned sessions

## Contract and status

This is the accepted target contract for session-version freshness and automatic
permission revalidation. Session version storage and Rust/JWT field wiring are
implemented; explicit invalidation and coherent snapshot preparation are available.
Automatic invalidation triggers and request freshness enforcement remain planned. The permission matrix, machine
credential protocol, and audit-retention rules belong to their implementation tasks.

## Stored and signed state

`Session.authorization_version` is Rust `u32`, starts at 1, and appears within the
Session already embedded by access and refresh JWTs. It is not duplicated as an
independent token claim. PostgreSQL stores `user_sessions.authorization_version`
as BIGINT with a non-null default of 1 and a check from 1 through 4,294,967,295;
PostgreSQL signed INTEGER cannot represent all u32 values. Persistence uses checked
`From`/`TryFrom` conversions. No generic timestamps are introduced.

The required serialized version has no legacy default: credentials missing it must
sign in again at this field rollout. A stale refresh version remains renewable:
identity matching excludes the version, and renewal copies the current database
value. Session creation persists its supplied version (new sessions start at 1);
ordinary updates never write it back and cannot rewind a concurrent invalidation.
PostgreSQL-to-Rust mapping checks representability and rejects zero to match storage.
AuthService::invalidate_permissions(organization_id, user_ids) increments the
versions of all non-revoked sessions for the supplied users in that organization.
One set-based UPDATE adds 1 to the stored value and returns the affected-session
count; duplicate user IDs do not increment a session twice. Empty input returns 0.
It uses the current scoped connection and joins a caller-owned transaction without
starting one. The future role/group service resolves affected users and calls this
method alongside its authority writes. No role service or automatic invalidation
trigger is implemented. It does not revoke sessions, rebuild snapshots, or issue
tokens. Storage errors propagate. No application overflow check or retirement
workflow is added; PostgreSQL retains the existing range constraint. Request
freshness enforcement remains planned.

Session ID, user ID, and organization ID establish identity. Revocation remains
separate from version mismatch. The access token also carries a signed, bounded
permission snapshot derived from accepted Cedar policy source and current direct
and group-assigned roles. Policy-write APIs accept source built and edited in the
frontend; [policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring)
defines independent server validation before persistence or snapshot issuance. The
[snapshot format](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot)
defines compact Cedar scripts and principal relationships. Size budgets and
publication/resource restrictions remain required before implementing issuance. Never silently truncate grants. Refresh
tokens convey renewal authority, not an application permission snapshot.

Increment atomically on authority changes. Normal refresh never increments, resets,
or rewinds the version. No application overflow check or automatic session-retirement
workflow is added; the existing database range constraint remains. An access version ahead of the authoritative row is invalid;
do not renew against an older replica or reset the stored value.

## Fast path

After signature/type verification, match session ID, user ID, and organization ID
in one indexed primary-database read. Project only version and revocation/active
state. No display-name join, role traversal, write, lock, or explicit transaction
belongs in this successful read path. Missing or revoked sessions fail closed.
A database failure returns a retriable server error and never proceeds using a
JWT alone. Credential-clearing behavior for temporary failures must be reconciled
with the existing cookie contract before integration.

Matching unexpired access claims proceed to local Cedar checks using the signed
snapshot and the real resource organization. Resource data needed for the business
operation is not eliminated by this lookup. Reuse the trusted context within the
request so nested services do not repeat freshness queries. Internal and worker
entry points establish an equivalent server-verified context; accepting an
arbitrary actor struct must not bypass checks.

## Revalidation and token transport

On permission-version mismatch, rebuild current user, organization, membership,
custom-role, group, and grant authority. Reject disabled or removed principals;
never just replace the version field on old claims. The original business action
runs at most once and only after evaluating the rebuilt snapshot.

Cookie mode uses the valid refresh cookie and existing Origin/same-origin checks
to renew within the server request, set permitted replacement cookies, and return
the original endpoint response. The user does not request a new login/session or
make a separate browser refresh call. Concurrent request handling must prevent
unbounded rebuild storms; any shared/coalesced result must be keyed to the full
session scope and checked version, respect token lifetimes, and avoid sharing
credentials across delivery modes. Do not cache a freshness result across requests.

A valid unexpired bearer access token may receive updated permission claims at its
original expiry, without extending lifetime or minting refresh credentials. New
lifetimes require valid refresh authority through the token-delivery contract.
Explicit Bearer credentials never fall back to browser cookies. Specify replacement
token transport and lifetime metadata in Rust/OpenAPI before implementing this
path; clients consume the shared contract. Expired access tokens cannot authorize
normal operations. Forged, ambiguous, wrong-variant, or wrong-scope credentials
cannot trigger renewal.

A refresh token with an older embedded permission version may renew after current
session validation. Its mismatch is not evidence of replay or session revocation.
The existing reusable-refresh lifecycle remains distinct from this permission
version. Refresh-token rotation or sender-constraining requires its own accepted
contract; it must not be inferred from the version mechanism.

Legacy access tokens lacking a permission version or snapshot must not be treated
as matching version 1. Define a rollout that renews eligible legacy cookie sessions
with valid refresh authority and denies unsupported legacy access. Changing the
session schema does not authorize migration execution during documentation or
ordinary verification.

## Atomic invalidation and coherent snapshots

Changes to an individual assignment invalidate every active session for that
membership. Changes to a custom role or group invalidate sessions for all directly
or transitively affected members according to the accepted group model. Account
or organization disablement and membership removal must update/revoke the affected
sessions atomically with the authority change. Restrict creation of new sessions
concurrently with disable/removal so they cannot escape invalidation. Organization
switching changes scope and increments that session's version together.

Plan the affected set and validation outside write transactions; PostgreSQL must
still guard concurrent membership/assignment changes through set-based conditional
writes, constraints, and dependency ordering. Group dependent writes in the shortest
transaction preserving correctness. Never hold it across HTTP, email, Cedar work,
or token signing. Database permissions must prevent uncoordinated grant mutations.

Build coherent existing-session authority using the single primary PostgreSQL
statement defined in [policy snapshots](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot).
It reads session version, active identity/membership, and all assignments from one
MVCC snapshot. Do Cedar work and token-size preflight after the read. Reject caller
transactions for preparation; do not issue from uncommitted or older transaction
views. Later commits can stale the complete bundle; never replace only its version.
New-session issuance and deployment-wide policy activation remain separate work.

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

## Performance and acceptance

Use pooled connections and a primary-key lookup; add indexes only for demonstrated
invalidation/query patterns. No distributed Cedar server, shared freshness cache,
or read-replica staleness is required. Keep compiled policies reusable, bound
snapshot size, and aggregate checks for lists rather than making a remote call
per result. If resource relationships are read from current storage, preserve
organization scope and account for their read cost.

Measure p50/p95/p99 authentication-plus-authorization overhead, throughput, query
count, token bytes, cold/hot policy evaluation, permission-change fan-out, concurrent
revalidation bursts, and error behavior. Agree on numeric budgets before final
benchmark acceptance; no library benchmark proves application performance.

Acceptance includes matching-version requests with exactly one freshness read;
role/group revocation affecting the next lookup after commit across application
instances; missing/revoked/disabled/foreign identities denied; no stale-snapshot
stamping under concurrent changes; bearer expiry preserved;
cookie renewal without a separate browser refresh; and no duplicate business side
effects. Authorization checked before a later commit does not cancel work already
in progress. Recheck authority immediately before sensitive deferred external work.
