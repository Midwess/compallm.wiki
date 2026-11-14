# Permissions and authorization

[Home](https://github.com/Midwess/compallm/wiki/Home) → Permissions and authorization

## Decision and implementation

Accepted architecture: embedded Cedar, custom roles and groups, signed access-token
permission snapshots, and an authoritative session-version check. Implement this
foundation end to end before expanding other features. Session validation, cookie renewal and lazy request authorization context are implemented. Request-scoped database row security is implemented; Provider creation and organization settings enforce explicit member permissions. Private RBAC methods also check actions and targets; management API exposure remains planned. The permission matrix and
remaining policy gates below must be settled in the first relevant subtask.

[Cedar RBAC guidance](https://github.com/Midwess/compallm/wiki/Authorization-cedar-rbac-guide)
explains language semantics and official modeling conventions separately from application decisions.

[Naming and vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
defines the controlled identifiers for future schemas and policies.

## Responsibilities

[Core schema definitions](https://github.com/Midwess/compallm/wiki/Authorization-core-schema)
use infallible SystemPolicy fragments on existing entities, assembled once. The composable condition API and initial protected service checks are implemented.

Cedar RBAC is limited to organization-member permissions. Personal user/profile, authentication and session operations use verified user identity and explicit ownership checks in their own API/services; sensitive changes retain reauthentication and recovery safeguards. Core owns typed actions, organization/resource scope, Cedar evaluation, and trusted
actor context. Domain services authorize before acting, including internal and
background entry points. PostgreSQL owns memberships, custom roles, groups, grants,
sessions, scoped queries, and concurrency guards. Implemented [row security](https://github.com/Midwess/compallm/wiki/Authorization-row-security) binds Cedar read decisions and organization scope to PostgreSQL RLS, protecting direct repository reads from omitted filters. Core services retain action checks. Shared Axum route middleware authenticates credentials, checks freshness,
transports replacements, and supplies verified identity through request extensions.
A stateless authorization middleware projects the verified identity into a request-local context after authentication. GraphQL and ordinary handlers can access it; Core services own authoritative action/resource checks. Portal consumes server capabilities; it cannot grant
access. Provider entities remain business input, with actor context separate.

The [capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
proposes the enterprise action vocabulary across current business areas. It is
review input for task #55, not an accepted built-in-role grant matrix.
Read discovery remains organization-wide. Prepared data-protection rules can restrict individual-resource actions to specific model identities; management authoring and service enforcement remain separate work.

Cedar runs inside Rust without a separate server. The frontend builds editable
Cedar source; policy-write APIs accept a Cedar rules string. Rust parses and
schema-validates it, enforces scope and delegation, and persists accepted source.
Cache parsed policy sets by role identity, accepted source content hash, and schema compatibility; load assignments when building a snapshot.
[Cedar policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring)
defines bidirectional source editing and validation. [Policy snapshots](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot)
define the signed Cedar bundle and its transport bounds. Session restrictions can narrow grants;
merging additional Cedar permits must not expand authority. Deny missing grants,
foreign-organization resources, invalid policies, and unavailable authorization
state. Provider read exposes provider credentials and secret-header values.

One organization-scoped resource read action covers both listing and individual reads. The initial RLS bridge can bind all supported read decisions without a per-query action argument. Field protections and individual-resource grants remain separate constraints.

Core defines MemberPermission as the organization-bound checking object. Typed Rust definitions supply Cedar entity ancestry, attributes, actions and context. Domain SystemPolicy implementations generate schema fragments; the same actions construct checks without repeating identifiers. Lazy request preparation requires verified, fresh authentication. Entity/context checks and initial service enforcement are implemented; administration endpoints remain pending; see the [Core schema](https://github.com/Midwess/compallm/wiki/Authorization-core-schema).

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

## Portal permission decisions

Portal uses a workspace-scoped PermissionController and CASL Ability populated
only from the authenticated permissionDecisions GraphQL query. Typed action and
resource enums come from the Rust-generated contract. Each result describes one
exact action/resource/context check; it does not grant authority or expose Cedar
source, policy IDs, or signed snapshots.

The query prepares current MemberPermission once, limits batches to 100 checks,
and derives organization scope from verified identity. Read visibility is checked
before resource decisions. Group/member decisions use Core RBAC orchestration to
load complete relationship facts; ordinary metadata reads remain RLS-scoped.
Contextual role assignments require both the relationship action and role
assignment/unassignment authority. Missing or inaccessible targets are denied
without distinguishing them; evaluation failures remain errors.

PermissionController preloads organization checks and loads exact resource checks
on first use. Results stay in memory for the workspace/session lifecycle.
Identity changes and sign-out cancel work and clear decisions. There is no polling,
realtime delivery, focus refresh, or automatic refresh after permission writes or
denied operations. Failed reads support explicit retry. Cached decisions can
remain stale until the workspace lifecycle restarts; services authorize every
protected operation independently.

Policy editing changes an unsaved role draft, never the current Ability. Personal
profile/preferences and authentication retain identity and ownership checks.
Provider/model/chat UI gates do not implement their pending production operations.

## Delivery and verification

Follow the ordered [implementation subtasks](https://github.com/Midwess/compallm/issues/54):
Cedar/catalog; persistence/invalidation; tokens/renewal; Core/API enforcement;
machine credentials/delegation; Portal administration/capabilities; audit and
performance verification.
Tasks maintain their contract and record agreed scope in the related issue.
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
