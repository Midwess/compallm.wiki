# Permissions and authorization

[Home](https://github.com/Midwess/compallm/wiki/Home) → Permissions and authorization

## Decision and implementation

Accepted architecture: embedded Cedar, custom roles and groups, signed access-token
permission snapshots, and an authoritative session-version check. Implement this
foundation end to end before expanding other features. Core session validation and GraphQL cookie renewal are implemented. A request-scoped authorization-context boundary is planned after authentication; Cedar business enforcement and management operations remain planned. The permission matrix and
remaining policy gates below must be settled in the first relevant subtask.

[Cedar RBAC guidance](https://github.com/Midwess/compallm/wiki/Authorization-cedar-rbac-guide)
explains language semantics and official modeling conventions separately from application decisions.

[Naming and vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
defines the controlled identifiers for future schemas and policies.

## Responsibilities

[Core schema definitions](https://github.com/Midwess/compallm/wiki/Authorization-core-schema)
use infallible SystemPolicy fragments on existing entities, assembled once. Runtime enforcement remains planned.

Core owns typed actions, organization/resource scope, Cedar evaluation, and trusted
actor context. Domain services authorize before acting, including internal and
background entry points. PostgreSQL owns memberships, custom roles, groups, grants,
sessions, scoped queries, and concurrency guards. Shared Axum route middleware authenticates credentials, checks freshness,
transports replacements, and supplies verified identity through request extensions.
A stateless authorization middleware projects the verified identity into a request-local context after authentication. GraphQL and ordinary handlers can access it; Core services own authoritative action/resource checks. Portal consumes server capabilities; it cannot grant
access. Provider entities remain business input, with actor context separate.

The [capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
proposes the enterprise action vocabulary across current business areas. It is
review input for task #55, not an accepted built-in-role grant matrix.
First-release model.metadata.read and model.use grants cover all models in the active
organization; individual-model grants are deferred.

Cedar runs inside Rust without a separate server. The frontend builds editable
Cedar source; policy-write APIs accept a Cedar rules string. Rust parses and
schema-validates it, enforces scope and delegation, and persists accepted source.
Cache parsed policy sets by role identity, accepted source content hash, and schema compatibility; load assignments when building a snapshot.
[Cedar policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring)
defines bidirectional source editing and validation. [Policy snapshots](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot)
define the signed Cedar bundle and its transport bounds. Session restrictions can narrow grants;
merging additional Cedar permits must not expand authority. Deny missing grants,
foreign-organization resources, invalid policies, and unavailable authorization
state. Management permissions do not expose provider credentials.

The authorization context borrows the already verified user access and its signed snapshot through shared request identity. It remains anonymous or carries the authentication failure until a consumer requests user authority. Construction performs no Cedar evaluation, policy parsing, role lookup, extra database query, or credential/cookie action. It is request-local, contains no global actor state, and does not itself grant permission.

A planned Core checker will accept verified actor information, a typed action and the actual scoped resource, build the required Cedar entities from verified organization scope, and enforce before protected reads/writes. Creation targets its trusted parent organization; individual operations target the actual resource; lists enforce visibility and tenant scope before pagination. Shared private helpers may reuse an established decision. Public session/authentication operations retain their own credential contract. A GraphQL field may delegate a field-specific check to the same Core boundary. Missing grants, foreign scope, malformed policies and Cedar evaluation diagnostics must not become permits; fail closed. Do not trust client-supplied scope or fabricate a default role matrix. Machine actors and all business service integrations require their own accepted contracts.

For performance, reuse one authentication freshness lookup and the verified snapshot throughout the request. Build/parse policy and entity data lazily when the first actual authorization check requires it; reuse it within the request. Any later bounded cross-request cache must key verified source and schema compatibility, never cache freshness/authorization decisions across requests. Measure parsing, evaluations, query counts, and latency before asserting budgets. The context projection alone does not implement enforcement.

## Request flow

```mermaid
flowchart TD
    Request[Protected request] --> Verify{Signature and token type valid?}
    Verify -->|No| Reject[Reject before business effects]
    Verify -->|Yes| Session[One indexed primary session lookup]
    Session --> Active{Session active and scope valid?}
    Active -->|No| Reject
    Active -->|Yes| Fresh{Access unexpired and version matches?}
    Fresh -->|Yes| Cedar[Cedar checks action and actual resource scope]
    Fresh -->|No| Revalidate[Validate renewal authority and rebuild current permissions]
    Revalidate --> Allowed{Current identity and snapshot valid?}
    Allowed -->|No| Reject
    Allowed -->|Yes| Replace[Issue replacement claims with current version]
    Replace --> Cedar
    Cedar --> Decision{Allowed?}
    Decision -->|No| Deny[Forbidden]
    Decision -->|Yes| Execute[Execute original operation once]
    Execute --> Response[Return result and permitted replacement credentials]
```

Valid access requests fetch only session version and active state, scoped by
session, user, and organization. A match reuses the signed permission snapshot
and evaluates Cedar locally. A mismatch rebuilds authority before executing the
original request. Missing, revoked, malformed, or foreign credentials never renew.
Expiry still requires normal refresh. Existing browser Origin protections apply.

Cookie requests renew automatically using a valid refresh cookie, without a
separate browser refresh request or interactive login. Stale bearer access returns
401 as expired: clients explicitly call the explicit refresh operation with a valid refresh
CWT, store returned credentials, and retry. No bearer replacement response headers
or cookie fallback are used. A stale permission version on a refresh token alone
does not revoke its renewal authority.

## Version and consistency

Use one `authorization_version: u32` per session, initially 1. Both CWT types keep
embedding Session; do not duplicate its version elsewhere in the claims. Store
PostgreSQL BIGINT constrained to `1..4294967295`, preserving the full Rust u32
range. Increment atomically on authority changes; never decrement or wrap. No
application overflow or automatic retirement workflow is added. Refresh copies
the current version and never increments it.

Commit role/grant changes, group membership changes, account disablement, and
all affected session invalidations together. Membership changes cover every
session of that member; shared role/group changes cover all affected members.
Role deletion holds an exclusive scoped row lock while collecting affected users,
removing the role, and invalidating sessions; new assignment links wait until commit.
Organization switching also invalidates the previous access snapshot. Snapshot
building must read a coherent permission/version state and never stamp old grants
with a newer version. Policy deployments must coordinate activation and invalidation
across instances. [Versioned sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions)
defines the race and renewal contracts.

Read the primary without shared authorization caching or replica reads initially.
A change committed before the lookup must affect that request. A request already
authorized can finish under its checked snapshot; sensitive deferred external work
reauthorizes before dispatch. One lookup concerns authority freshness, not every
business query. Measure query cost, refresh bursts, and invalidation fan-out.

## Delivery and verification

Follow the ordered [implementation subtasks](https://github.com/Midwess/compallm/issues/54):
Cedar/catalog; persistence/invalidation; tokens/renewal; Core/API enforcement;
machine credentials/delegation; Portal administration/capabilities; audit and
performance verification.
Each task publishes its detailed contract and records it in its issue before code.
Completion requires deployed-path business tests, generated API contracts, Portal
integration, durable security evidence, and measured latency/throughput. No
application code or migrations are executed by this documentation change.

## Policy gates

Custom roles and groups are required. [Scoped storage and assignment indexes](https://github.com/Midwess/compallm/wiki/Authorization-role-storage)
define direct roles, group roles, and member-only groups without nesting. Exact grants, private-content
access, delegation ceilings, membership-removal safeguards, Gateway key scopes, audit
retention, and numeric performance budgets remain decisions to settle in the
owning tasks. Their implementation cannot silently choose these business rules.
SSO, SCIM, and unrelated product endpoints follow separate feature scope.

[Login](https://github.com/Midwess/compallm/wiki/Login) · [Organization](https://github.com/Midwess/compallm/wiki/Organization) · [Providers](https://github.com/Midwess/compallm/wiki/Provider)
