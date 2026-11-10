# Core Cedar schema definitions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Core schema

## Contract and scope

Core depends directly on `cedar-policy`. Resource entities implement
`SystemPolicy { fn policy() -> SchemaFragment }` in their struct definition file.
Default-role Cedar source literals live on Role in its definition file. Membership
Cedar conversion lives with OrganizationMember; no separate organization cedar.rs
or .cedar source files are used. Each policy() method documents what every action
does, protects, targets, and additionally requires. Schema fragments declare vocabulary, never permit/forbid grants.

Cedar RBAC governs organization-member actions. Personal profile, account, authentication-method and session operations are outside this schema; their API/service flows require verified user identity, ownership and any relevant reauthentication or destructive-operation safeguards. The existing current-session identity and signout continue to use verified session ownership; other personal operations are not implemented by this schema. `User` remains a Cedar principal and relationship entity for organization permissions.

Each domain uses its typed `Policy::new(EntityType::...)` definition, converted once into a Cedar JSON schema fragment and cached with LazyLock. Invalid
application-owned declarations fail initialization. `authorization::all_policies()`
assembles and caches the complete schema, rejecting duplicate/unresolved definitions.
Untrusted role source remains separately fallible. Provider creation and organization settings services require explicit member permission. Private RBAC operations also check their actions and targets. Administration APIs and policy-publication safeguards remain pending.

Existing stored role source that refers to removed list, detail-read, personal account or session actions is invalid under this schema. Inventory and agree on a reviewed policy migration before enabling enforcement; do not silently rewrite stored source or alter already-published token dictionary migrations.

## Typed policy vocabulary

Core defines a Rust `Policy` model covering each current Cedar entity and action, with typed resource and principal kinds, parent relationships, attributes and required action context. Convert it to Cedar JSON and `SchemaFragment` using `cedar-policy`; the same action values convert to Cedar action IDs for permission checks. Enum values cover the organization RBAC schema and never create grants. Personal account and session actions are excluded. `SystemPolicy` domain implementations use these typed definitions as their sole schema source; semantic parity with the earlier schema is verified before migration. existing permit/forbid role source remains separately parsed and schema-validated. Keep role source editable and preserve policy IDs, ownership boundaries and contextual assignment safeguards.

## Protected actions

All actions use namespace `Compallm` and principal type `User`. A declaration is
not a grant. The [controlled vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
owns the names. Creation/listing target existing containers.

| Definition | Actions and target |
| --- | --- |
| Role | `role.read`, `role.create` target Organization; `role.policy.read/update`, `role.metadata.update`, `role.delete`, `role.assign/unassign` target Role |
| Group | `group.read`, `group.create` target Organization; `group.metadata.update`, `group.member.add/remove`, `group.role.assign/unassign`, `group.delete` target Group |
| Organization | `organization.settings.read`, `organization.settings.update`, `organization.delete` target Organization |
| OrganizationMember | `member.read`, `member.invite` target Organization; `member.remove`, `member.role.assign`, `member.role.unassign` target Member |
| Provider | `provider.read`, `provider.create` target Organization; `provider.configuration.update`, `provider.delete`, `provider.credential.replace` target Provider |
| ProviderModel | `provider.model.read` targets Organization; `provider.model.create` targets Provider; configuration/pricing updates and delete target ProviderModel |
| Model | `model.read`, `model.create` target Organization; configuration/pricing updates, delete, use and route changes target Model |

Role assignment requires typed `context.role`; route changes require typed
`context.providerModel`. References identify the other endpoint, not proof of
existence, organization consistency, or delegation authority. Services verify both
ends.

## Composable permission checks

`authorization::condition::check::CheckPermission` defines `check_permission(&MemberPermission)` and `.and(other)`. Organization-scoped `Action` values implement the trait directly. Resource actions must bind an actual entity using the `ForAction` extension. Implementations live under `authorization/condition`, grouped by resource and contextual relationship.

```rust
use compallm_core::authorization::{
    condition::{CheckPermission, ForAction},
    policy::Action,
};

Action::ProviderCreate.check_permission(&permission)?;
provider.for_action(Action::ProviderDelete).check_permission(&permission)?;
(&target_member, &role)
    .for_action(Action::MemberRoleAssign)
    .and(role.for_action(Action::RoleAssign))
    .check_permission(&permission)?;
```

A tuple supplies the target and related entity for one contextual request. AND combines separate requirements, supports nesting and stops on the first denial or evaluation error. Both must pass before business effects. The tuple does not automatically authorize delegation; services compose the additional role check explicitly.

Checks use entity IDs, organization ownership, enabled state and declared ancestry. No provider credentials or policy source are supplied as resource attributes. The evaluator rejects foreign scope, wrong resource kinds, missing or mismatched context, and inconsistent entity facts. Actor relationships come from the prepared permission and cannot be replaced by target data. Policies remain parsed once, and every evaluation diagnostic fails closed even when another permit matches.

The condition API performs no database reads or effects. Services must supply actual resource records and separately maintain concurrency, Owner and other business invariants. Authentication and freshness remain responsibilities of the trusted caller boundary. Protected service methods receive `&MemberPermission` per operation. Organization creation uses verified user identity; registration keeps its verified signup flow.

## Service and identity boundaries

Provider creation requires `provider.create` and `provider.model.create` on each freshly identified parent provider before persistence. Batches remain within the member’s organization. Organization settings updates derive their target organization from the supplied permission and require `organization.settings.update`.

Private RBAC methods derive organization scope from the permission. Role assignment/unassignment requires both the contextual member-role action and `role.assign/unassign`. Creating a group with initial roles additionally requires `group.role.assign` and `role.assign` for each role. Group membership changes require the contextual group-member action. Authorization precedes idempotent returns and writes; existing Owner safeguards and invalidation remain. These methods are not exposed as administration APIs.

Organization creation uses an authenticated user, with no existing organization membership required. Registration remains behind verified signup authority. Personal profile, account, authentication and session operations retain identity/ownership checks rather than organization RBAC. Public profiles grant no membership enumeration, private settings, or mutation authority; their projections exclude secrets and authentication state. Management self-change, delegation ceilings and concurrency safeguards remain gates before API exposure.

Provider read includes credentials and secret-header values; updates exclude key replacement. Upstream costs and organization-facing prices use separate actions. Disabled models may be inspected or managed; invocation retains its availability and routing checks.

## Entity data and verification

Organization-owned Core resources expose organization references and ancestry.
Member references user; ProviderModel references provider and enabled state;
Model exposes enabled state. User has Role, Group, and Organization parents; Group
has Role and Organization parents. Neither Role nor Group can parent another Group. Role/Group
are domain entities owning their schema fragments; runtime entity builders supply verified-active memberships.
Schema validation does not establish tenant isolation or authentic relationships.

Configuration/value objects and tokens are not resources. Domains without Core
entities remain excluded. Existing preview source is not silently renamed or
aliased. Default Owner/Admin/Member policy definitions follow
[record-backed roles](https://github.com/Midwess/compallm/wiki/Authorization-role-storage#role-and-group-integration).
Ownership recovery remains separate. Tests validate action targets, absent profile-read actions, sensitive
field boundaries, contexts, inheritance, conflicts, and disabled
model behavior. Verify formatting, Clippy, Rustdoc, and focused tests without
starting the application or applying migrations.

## Identities

Core constructors generate identities through Hero. Role defaults render policies using generated record IDs. Provider creation initializes provider/model IDs and derives parent scope before persistence. PostgreSQL restoration and record fixtures preserve stored IDs. Membership and assignment records use composite parent keys. [Role storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage) defines assignment integration.
