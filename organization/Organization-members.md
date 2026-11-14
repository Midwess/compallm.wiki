![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Membership administration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Membership administration

Membership records associate users with an organization, direct roles, and groups.
Role/group assignment relations and generated role identities follow
[role storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage).
Default labels confer no authority; policies and assignments do. Group management and the member directory are implemented. Invitations and broader membership administration remain planned.

Member queries operate within the current organization. Membership creation times and presence activity are not recorded; do not infer joined dates or last-seen activity from IDs.

## Membership lifecycle

Decision: active, left and removed membership states, voluntary leave, and reinvitation are accepted. Implementation: planned.

Retain the `(organization_id, user_id)` key and introduce a dedicated membership-status enum rather than reusing UserStatus. There is no suspension/restoration operation. Leave and administrative removal retain membership and accounting records, clear direct role/group assignments, and revoke affected organization sessions and API keys atomically. Other organizations remain unaffected. Rejoining requires an invitation and explicit new grants; old privileges and revoked credentials are not restored.

Planned leave and administrative membership-removal workflows must define last-owner protection. Group relationship changes follow their Cedar authorization without an additional last-owner rule. The exact ownership-authority contract must be defined before these writes ship;
never infer ownership from a reserved ID or display name. Core update services enforce lifecycle and delegation rules. Session renewal, organization switching, machine authorization and sensitive background work must reject inactive memberships. Preserve usage attribution; do not implement removal as a cascading hard delete.

## Invitations

Proposed storage is `organization_invitations`: application-generated ID, organization ID, normalized recipient email, inviter user ID, unique token digest, expiration, optional accepted time/accepting user and revocation time. Store no plaintext invitation secret. Invitation role/group relations reference organization-scoped RBAC records. No generic timestamps are required.

Acceptance authenticates the recipient and checks the verified email, invitation state and permitted grants. Create or reactivate membership and apply explicit grants in a short transaction. Send email outside transactions. Proposed resend behavior rotates the secret and invalidates old links; final expiry, duplicate-invitation, resend and acceptance-time delegation checks remain to be agreed.

## APIs and shared queries

The member directory is implemented below. Voluntary leave, administrative removal, and invitation operations remain planned. Authorized read handlers can use scoped repositories directly; writes use Core services.

Member directory pagination uses the shared query contract and PostgreSQL page planner, with scoped filtering before pagination and deterministic identity ordering.

## Remaining rules

Invitation authority and exact grants, acceptance-time authority revalidation, ownership transfer, member visibility, resource retention/transfer, budget behavior on rejoin, final invitation constraints and error contracts remain to be settled. Account/organization deletion has separate retention requirements. Audit evidence covers invitation, acceptance, leave/removal and grant changes without exposing invitation secrets.

Per-member usage budgets are governed by the [Gateway](https://github.com/Midwess/compallm/wiki/Llm-gateway-member-limits), independently of membership role. See [organization architecture](https://github.com/Midwess/compallm/wiki/Organization).

The accepted [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
includes custom roles and groups, scoped enforcement, and atomic invalidation of
affected sessions when grants or group membership change. Group writes and their
Core checks are implemented below; broader membership workflows remain separate.


## Group editor and member directory

The group editor creates an empty persisted group from the sidebar add action and
opens the same detail page used for existing groups. Metadata commits on blur or
Enter; membership switches and role selections commit on change. The settings
sidebar requests only group ID and name. Group detail loading belongs to the
group controller, with roles and the initial member page composed in one request.

`members` lists memberships in the verified active organization. The protected
projection contains a string ID, display name, email, and availability. It requires
`member.read`. Authenticated user profiles can also expose email. Member repositories obtain organization and actor identity from DbContext rather than accepting duplicate parameters, and execute scoped SeaORM reads under RLS. Missing organization authority rejects the operation.

`Member.effectiveRoleIds` contains direct and group-inherited role identities;
`Member.groupIds` contains the member's group identities. Both fields require
`member.read` and `group.read` and expose identities without policy source.
The repository loads relationships in batches for the current page under RLS.
The group controller selects these fields on initial, searched, and subsequent
member pages and supplies confirmed facts to the Cedar worker. Unknown facts
remain restricted; complete empty relationships are represented by empty lists.
This lets contextual group changes evaluate other members without assuming that
only the current actor has known relationships.

`Group.memberIds` returns the complete set of assigned member IDs and requires both
`group.read` and `member.read`. The editor combines those IDs with the paginated
`members` query to determine inclusion and derives the member count from the IDs.
Group update responses refresh the IDs. Search matches display names or email
case-insensitively through typed filters. Pages default to 30 and are capped at
100; ID ordering supplies deterministic boundaries. Cursors bind to the actor,
organization, filters, and ordering. Loading or searching another page retains
selections and unsaved edits. Inactive users cannot be newly added; existing
memberships can be removed.

## Group mutations

`groupCreate`, `groupUpdate`, and `groupDelete` delegate to Core RBAC. Creation and
update return the shared Group payload. Detail exposes assigned roles and protected
member IDs; the complete role catalog requires `role.read`.

`groupUpdate(id, input)` accepts optional name and description plus explicit
`addMemberIds`, `removeMemberIds`, `addRoleIds`, and `removeRoleIds`. Omitted fields
remain unchanged. Membership changes never replace a collection reconstructed from
paged results. Inputs reject overlapping endpoints and duplicate identities. Names
trim to 1–128 characters, descriptions allow up to 128, and groups retain the
32-role limit. One mutation can apply several authorized deltas atomically.

Metadata requires `group.metadata.update`. Member changes require the actual
contextual `group.member.add/remove` action. Role changes require contextual
`group.role.assign/unassign` and the target role's `role.assign/unassign`. Both
endpoints must belong to the verified organization. Authorized changes can remove
an Owner role from a group or remove membership in such a group. These operations
have no additional last-owner restriction; direct Owner-role protections remain
separate.

Core loads the scoped resource for authorization before writes, then rechecks the
locked current group in an explicit root write transaction. Writes lock referenced roles, the group, and affected memberships
in deterministic order. Relationship changes preserve direct member roles and
other groups. Changed members' sessions are invalidated in the same transaction;
role changes invalidate all affected group members. Metadata-only changes and
idempotent relationship operations do not invalidate sessions.

Deletion requires `group.delete` and zero group members, rechecked under the group
lock. A populated group returns `GROUP_ASSIGNED` with status 409. Role links alone
do not block deletion of an empty group. Foreign-key and management locks serialize
new assignments against deletion. Success removes the sidebar item and opens
`settings/blank`; failure retains the group and confirmation dialog. API failures
use the shared toast Retry action and retain drafts. Navigation cancels unsent
commits and ignores obsolete reads and responses.
