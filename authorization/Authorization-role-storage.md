# Role and group storage

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Role and group storage

## Contract and scope

Organization-scoped role/group storage and direct/group assignments are accepted.
Migration definitions are supplied without execution. This foundation defines roles,
groups, memberships, Cedar schema/conversions, and default-role creation during
organization creation. Role management services, publication checks, mutation APIs,
session invalidation, permission snapshots, and request revalidation remain planned. The required direct role is stored in `organization_members.role_id`; group memberships and group-role assignments use join tables.

Roles retain canonical Cedar source as defined in
[policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring#role-persistence).
Role names have a maximum of 64 Unicode characters and group names 128, after
trimming surrounding whitespace; both must be nonblank. These limits follow
[AWS IAM's role and group name limits](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html).
The AWS character-set and case-insensitive uniqueness rules are not adopted.
Role construction normalizes and validates its name before generating an ID;
group construction normalizes and validates its name before generating an ID.
Groups contain a positive application-generated ID, organization ID, nonblank
case-preserved name unique within that organization, description defaulting to an
empty string. Roles include an org_owner boolean, identifying the organization Owner role independently of its name or generated ID. Role::org_owner() exposes the marker. Organization bootstrap marks its Owner role; custom roles are unmarked. Role::ensure_deletable rejects deletion of a marked Owner role. The migration marks existing roles currently named Owner; organizations without one require manual recovery. Only one role per organization may be marked. Direct Owner assignments may change only through an active direct Owner while at least one active direct Owner remains. Owner cannot be assigned through groups; entity validation and database constraints enforce this. Owner policy editing remains open. Actors holding the relevant Cedar permissions may publish policies and delegate roles or groups, subject to organization scope and Owner safeguards; those permissions can confer authority broader than the actor currently holds. Roles and groups have no edit revision; only sessions carry the
authorization version. No generic timestamps
or persisted visual projections are added.

Every member has exactly one required direct role and can join multiple groups. Effective grants also include the groups’ non-owner roles.
Group membership references organization membership, not a bare user identity.
Groups contain members and assigned roles; nested groups are not represented.
Each group can have at most 32 distinct assigned roles from its organization. Group construction rejects foreign or duplicate roles and more than 32 roles before allocating an ID; group role updates enforce
the same limit atomically under the group lock.
Assignment tables have no surrogate ID or timestamps. Composite primary keys
prevent duplicate assignments. Every new table contains `organization_id` and
every new primary, unique, and secondary index begins with that column.

OrganizationMember assigns direct roles and group memberships by organization-scoped
identity; duplicate assignments are no-ops and foreign records are rejected. Role replacement changes the scalar role. Group unassignment removes only that group; inherited roles remain attached through the other groups. Saving membership assignments replaces the required direct role and group links, never the group's own
roles. Save compares the previously read assignments under a membership lock and
rejects concurrent changes. Ownership administration must preserve an active direct Owner; its management API owns the concurrency guard. Group removal is idempotent; the RBAC service authorizes it using the actual group and member. The repository saves validated changes. Group-role constraints reject Owner links independently of the caller. Assignment writes and affected active-session version
increments commit together. An unchanged save does not invalidate sessions. This
storage operation does not authorize a caller; management workflows must perform
the applicable Cedar and delegation checks before invoking it.

## Required direct role

`m20261115_000040_single_member_role` copies each member’s required direct role into
`organization_members.role_id` and drops `organization_member_roles`. The column is
non-null and has a composite foreign key `(organization_id, role_id)` to the role’s
organization-scoped identity. The `(organization_id, role_id)` index supports direct
assignee reads. A role referenced by a membership cannot be deleted. Membership
creation writes its role in the same row; replacement updates that column under the
membership lock without rebuilding group links.

Before applying the migration, repair memberships with zero or multiple direct roles.
The migration refuses ambiguous grants. It removes legacy Owner links from groups,
increments affected active-session authorization versions, and preserves direct roles
and group memberships. A false-only group assignment marker participates in a foreign
key to the role’s Owner marker, so a group cannot grant Owner or promote a grouped
role to Owner. Downgrading schema constraints does not restore removed group grants.

Policy snapshots carry one direct-role identity; follow the coordinated token cutover
in [Policy snapshot](https://github.com/Midwess/compallm/wiki/Authorization-policy-snapshot#payload).

## Query indexes

| Table | Primary key | Additional index | Supported reads |
| --- | --- | --- | --- |
| `organization_roles` | `(organization_id, id)` | unique `(organization_id, name)` | Organization role listing and identity lookup |
| `organization_groups` | `(organization_id, id)` | unique `(organization_id, name)` | Organization group listing and identity lookup |
| `organization_members` | `(organization_id, user_id)` | `(organization_id, role_id)` | Required direct role; affected members for role changes |
| `organization_group_members` | `(organization_id, group_id, user_id)` | `(organization_id, user_id, group_id)` | Group members; groups for a member |
| `organization_group_roles` | `(organization_id, group_id, role_id)` | `(organization_id, role_id, group_id)` | Group roles; groups affected by a role change |

All relationship foreign keys include organization ID. They reference scoped role,
group, and membership keys, preventing cross-organization assignment. Deleting a group or membership cascades to its group links; direct role references block role deletion; future runtime deletion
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

Core Role stores organization/id, name, description, canonical Cedar source.
Group stores organization/id, name/description and assigned
roles. OrganizationMember exposes its required direct role and groups separately; group roles
remain inherited. Checked TryFrom conversions produce Cedar entities/entity slices
and parse Role source fallibly. Cross-organization relationships and conflicting
role identities fail. Schema validation does not establish a trusted actor.

Default Owner/Admin/Member roles are persisted records with application-generated IDs. No IDs are reserved; the org_owner marker identifies Owner independently of its name. Role::defaults(organization_id) generates the IDs internally
before organization creation writes and renders default Cedar using those actual IDs,
and assigns the returned Owner record to the creator in the same transaction.
Initial source remains explicit rather than an expanding wildcard.

Owner receives current organization-scoped operations. Admin receives organization
management and custom-role/group management, excluding organization deletion and
Owner delegation. Member receives model discovery, model metadata, and enabled-model
invocation only. Personal account/session baseline is separate from organization
roles. No default source permits foreign-organization resources or credential export.
Role creation and deletion are private service operations; Cedar actor authorization and publication scope checks remain required before exposure. Creation constructs and validates the Role before persistence. Deletion checks Role::ensure_deletable, serializes concurrent role and linked-group assignments, reads affected direct and group members, deletes the role and increments their active session versions in one transaction. The persisted role is rechecked under an organization-scoped `SELECT ... FOR UPDATE`
lock, held until deletion and session invalidation commit. Its conflict with
foreign-key checks blocks new direct assignments and group-role links while the
service collects affected users. Existing linked groups remain locked during that
collection. Assignment inserts use their foreign-key locks to coordinate with
deletion; they take no separate exclusive role lock. These locks belong to
management writes; matching-version authentication uses its existing session read.
Deletion cascades assignment links; failures roll back both deletion and invalidation. No fixed-ID database
protection establishes built-in identity.

The new migration inserts defaults for existing organizations, backfills every
legacy enum assignment into organization_member_roles, then drops the old role
column/type. Collisions fail rather than overwrite data. Downgrade refuses custom,
multiple, or group membership assignments that cannot be represented by the old
single-role column. All indexes and queries retain organization scope.

Membership hydration uses SeaORM entity queries and typed joins, avoiding per-group N+1 queries.
Group and member creation use short scoped transactions when their dependent
assignment inserts require multiple writes. Role/group/member locks use SeaORM
locking queries; persistence does not construct SQL strings.
Signin selects the lowest-ID active organization membership, regardless of assigned
roles. JWTs, current-user APIs and Portal identity no longer carry organizationRole;
access authority is represented by PolicySnapshot. There is no compatibility role
mapping or HTTP role-label guard. Core Cedar enforcement remains separate work.

Existing backfill migration history is preserved. A cleanup migration drops the
fixed-ID protection trigger/function without changing existing role IDs, source or
assignments. Existing records are ordinary dynamic roles; no reseeding or renaming
is performed. Migration definitions are supplied without executing them.

## Implementation boundary

Role/group CRUD services, token-dependent role authorization, publication limits,
delegation ceilings, and role-edit session invalidation are outside this foundation.
Future management workflows must enforce those contracts before writes are exposed. The default policy action declarations do not expose management APIs
or enforce permissions by themselves. Session-version storage supplies a schema
for later invalidation; no role-edit invalidation path is implemented here.
