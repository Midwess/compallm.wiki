# Role and group storage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Role and group storage

## Contract and scope

Organization-scoped role/group storage and direct/group assignments are accepted.
Migration definitions are supplied without execution. Runtime Cedar enforcement, publication, session invalidation, and token revalidation
remain planned. Membership assignments use the join tables exclusively; the single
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

Core `Role` owns organization/id, name, description, canonical Cedar source,
positive revision, and optional builtin_key. `Group` owns organization/id,
name/description/revision and assigned `Vec<Role>`. `OrganizationMember` exposes
`roles: Vec<Role>` for direct assignments and `groups: Vec<Group>` for inherited
roles. Never flatten inherited roles into the direct collection. Effective-role
iteration combines both for snapshot building and compatibility display.

Owner/Admin/Member are protected rows identified by immutable builtin_key values
owner/admin/member, not an enum or editable display name. Reserve role IDs 1/2/3
within each organization for those default rows. New organizations insert those
rows with the organization; signup assigns the stored Owner record. The migration
creates defaults for existing organizations and copies every legacy enum assignment
into organization_member_roles before dropping the old column/type. Key/ID/name
collisions fail instead of overwriting data. Owner source grants the explicit current organization-scoped action catalog,
including role/group administration, bounded to its organization. Personal-account
and session operations are excluded. Admin/Member retain empty Cedar source until
their grant matrix is accepted; existing signin compatibility is preserved.

A unique index on (organization_id, builtin_key) prevents duplicate built-ins.
Database guards reject protected-role edits/deletion while allowing deletion through
organization cascade; custom roles cannot be promoted by changing builtin_key.
Custom role names such as Owner do not acquire privilege. A downgrade refuses
memberships that cannot be represented by exactly one direct protected built-in
assignment, and refuses group membership rather than discarding authority. No
migration execution is included in this work.

Membership hydration uses a scoped member/organization read and set-based queries
for direct roles, groups, and all group role assignments. Every relation query
includes organization_id; group count must not produce N+1 queries. Signin's
existing owner/admin eligibility uses protected role keys from direct or inherited
assignments. Account switching remains available to other active memberships.

Use TryFrom for checked Cedar conversion: Role and Group become typed entities;
OrganizationMember becomes the User/Member/Organization/Role/Group entity slice.
Reject nonpositive/out-of-range identifiers, cross-organization relationships,
conflicting role identities, and invalid revisions. Parse accepted Role source
through Cedar's fallible APIs, never through SystemPolicy's static parser.
SystemPolicy implementations for Role and Group live beside their structs;
User retains references, without duplicate type declarations. These conversions do
not establish a trusted actor or authorize a database mutation.

The existing organizationRole token/API field remains a compatibility string
selected from protected builtin keys (owner/admin/member), or custom when none is
assigned. It never contains a role name or Cedar source. Existing JWTs carrying a
builtin string remain readable. Role/group details are not placed in JWTs; the
bounded permission snapshot and immediate freshness mechanism remain separate work.
Do not use this compatibility field to authorize custom-role operations.

## Enforced role operations

Core role listing/reading/creation/update load current membership and evaluate Cedar
against actual resources before persistence. Complete role reads require metadata
and policy-read authority. Policy creation/replacement additionally requires a
protected Owner until delegation ceilings are defined; metadata-only delegation
still follows explicit Cedar grants. Protected built-ins cannot be changed.
Custom inputs cannot set builtin_key or use reserved IDs 1/2/3. Creation accepts a
positive application-allocated role ID greater than 3 so exact source can reference
that identity; collision fails. No source is silently rebound or reformatted.

Custom source must parse, validate strictly, scope every principal to its owning
Role and every resource to its own Organization (optionally type-constrained), and
use explicit registered organization operations. Unscoped or personal-account
policies are rejected. This publication subset preserves conditions verbatim while
preventing tenant/role widening; richer forms require a reviewed publication contract.
Malformed source, evaluation errors, or revision conflict fail without side effects.

Accepted source changes and affected direct/group members' session increments commit
in one short transaction. At the u32 ceiling revoke the session instead of wrapping.
Plan/validate outside the write transaction. Middleware freshness/revalidation remains
separate and is not supplied merely by recording these increments.
