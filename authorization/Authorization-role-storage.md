# Role and group storage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Role and group storage

## Contract and scope

Organization-scoped role/group storage and direct/group assignments are accepted.
Migration definitions are supplied without execution. Runtime grants, publication,
session invalidation, and token revalidation remain planned. Built-in-role
representation and replacement of `organization_members.role` remain separate work;
new assignment rows do not bypass the existing authorization path.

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
