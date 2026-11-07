# Role and group storage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Role and group storage

## Contract and scope

Organization-scoped role/group storage and direct/group assignments are accepted.
Migration definitions are supplied without execution. Core role list/read/create/update, scoped persistence, and role-edit session invalidation
are implemented. General request-path Cedar enforcement, group mutation APIs,
permission snapshots, and token revalidation remain planned. Membership assignments use the join tables exclusively; the single
organization_members.role column and its enum are removed by a new migration.

Roles retain canonical Cedar source and edit revision as defined in
[policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring#role-persistence).
Groups contain a positive application-generated ID, organization ID, nonblank
case-preserved name unique within that organization, description defaulting to an
empty string, and positive BIGINT edit revision initially 1. No generic timestamps
or persisted visual projections are added.

Members can receive multiple distinct roles directly and through groups.
Group membership references organization membership, not a bare user identity.
Groups contain members and assigned roles; nested groups are not represented.
Assignment tables have no surrogate ID or timestamps. Composite primary keys
prevent duplicate assignments. Every new table contains `organization_id` and
every new primary, unique, and secondary index begins with that column.

## Query indexes

| Table | Primary key | Additional index | Supported reads |
| --- | --- | --- | --- |
| `organization_roles` | `(organization_id, id)` | unique `(organization_id, name)` | Organization role listing and identity lookup |
| `organization_groups` | `(organization_id, id)` | unique `(organization_id, name)` | Organization group listing and identity lookup |
| `organization_member_roles` | `(organization_id, user_id, role_id)` | `(organization_id, role_id, user_id)` | Direct roles; affected members for role changes |
| `organization_group_members` | `(organization_id, group_id, user_id)` | `(organization_id, user_id, group_id)` | Group members; groups for a member |
| `organization_group_roles` | `(organization_id, group_id, role_id)` | `(organization_id, role_id, group_id)` | Group roles; groups affected by a role change |

All relationship foreign keys include organization ID. They reference scoped role,
group, and membership keys, preventing cross-organization assignment. Deleting a
role, group, or membership cascades to its assignment rows; future runtime deletion
must invalidate all affected sessions in the same commit. Organization deletion
cascades to roles and groups. Rollback drops relationships before parents.

## Session freshness

Add `user_sessions.authorization_version BIGINT NOT NULL DEFAULT 1` constrained to
`1..4294967295`. Its runtime type is u32; monotonic increments, overflow retirement,
coherent snapshots, and atomic invalidation follow
[versioned sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions).
The column alone does not implement those operations or change existing JWTs.

Keep the existing session identity primary key and organization/member index
`(organization_id, user_id)`. Add `(organization_id, id, user_id)` for the scoped
session freshness lookup. No user-only index is introduced. Matching-version
requests read session freshness only; assignment traversal belongs to snapshot
construction. Role changes find direct members and role-linked groups through
reverse indexes, then group members and their sessions within the same organization.

Schema checks verify constraints, index order, migration registration, and reverse
ordering using mock connections. Real migration execution requires explicit authorization.

## Role and group integration

Core Role stores organization/id, name, description, canonical Cedar source, and
revision. Group stores organization/id, name/description/revision and assigned
roles. OrganizationMember exposes direct roles and groups separately; group roles
remain inherited. Checked TryFrom conversions produce Cedar entities/entity slices
and parse Role source fallibly. Cross-organization relationships and conflicting
role identities fail. Schema validation does not establish a trusted actor.

Default roles are persisted rows with organization-local reserved IDs: 1 Owner,
2 Admin, 3 Member. There is no role enum or builtin_key column. Database name
uniqueness prevents duplicate names; editable names never establish authority.
Default identities remain protected by ID, and custom creation cannot use IDs 1–3.
Owner/Admin/Member records and their Cedar sources are inserted during organization
creation; the creator receives Owner in the same transaction. Initial source is a
fixed application-owned snapshot, not an automatically expanding action wildcard.

Owner receives current organization-scoped operations. Admin receives organization
management and custom-role/group management, excluding organization deletion and
Owner delegation. Member receives model discovery, model metadata, and enabled-model
invocation only. Personal account/session baseline is separate from organization
roles. No default source permits foreign-organization resources or credential export.
Default records cannot be edited or deleted except by deleting the organization.

The new migration inserts defaults for existing organizations, backfills every
legacy enum assignment into organization_member_roles, then drops the old role
column/type. Collisions fail rather than overwrite data. Downgrade refuses custom,
multiple, or group membership assignments that cannot be represented by the old
single-role column. All indexes and queries retain organization scope.

Membership hydration uses set-based reads for direct roles, groups, and group role
assignments, avoiding per-group N+1 queries. Signin preserves owner/admin eligibility
using persisted default IDs; names do not matter. Existing organizationRole JWT/API
values remain compatibility labels owner/admin/member/custom, selected from assigned
default IDs. They contain neither editable names nor policy source and cannot
authorize custom-role operations. Bounded snapshots/freshness remain separate work.

## Enforced role operations

Core list/read/create/update authenticate a signed access credential and verify its
current session, active user, and scoped membership before evaluating Cedar. Complete
reads require metadata and policy-read authority. Custom source publication is
restricted to default Owners/Admins until a general delegation contract is defined;
Admin cannot publish actions beyond its explicit default action ceiling; publishing
role-delegation or group-membership actions remains Owner-only until a general
delegation proof is available. Admin group membership changes also exclude groups
carrying Owner authority. Existing
custom roles can delegate metadata operations through Cedar. Default rows cannot
be changed. API field validation is not duplicated by a Role.validate method;
checked persistence conversions and Cedar publication/security checks remain.

Custom source must parse, validate strictly, scope principals to the owning Role,
and scope resources to its Organization. Only explicit registered organization
actions within the publisher's ceiling are accepted. Source is preserved verbatim;
unscoped, personal-account, template, and over-limit source is rejected (64 KiB source and 128 statements for these operations). Custom
creation requires an application-allocated ID greater than 3 so exact source can
reference the new identity without rewriting. Invalid source, denial, or revision
conflict has no write side effects.

Conditional role updates and affected sessions' increments commit together in one
short transaction. Session overflow revokes rather than wraps. Metadata-only edits
also invalidate conservatively. All policy parsing/evaluation and state reads occur
before dependent writes. This does not yet implement middleware freshness, token
revalidation, or concurrent assignment administration.
