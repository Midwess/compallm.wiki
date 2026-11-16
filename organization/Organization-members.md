![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Membership administration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Membership administration

Membership records associate users with an organization, one required direct role, and zero or more groups.
Role/group assignment relations and generated role identities follow
[role storage](https://github.com/Midwess/compallm/wiki/Authorization-role-storage).
Default labels confer no authority; policies and assignments do. Group management and the member directory are implemented. Invitations are implemented. Multiple direct Owners and ownership changes are implemented. Leave/removal remains separate work.

Member queries operate within the current organization. Membership lifecycle timestamps and presence activity are not recorded. The directory Joined value is derived from the member/user distributed ID through Hero’s UTC timestamp extraction. It is an ID-derived date, not a separately persisted membership event. Last-seen activity remains unavailable.

## Membership lifecycle

Decision: active, left and removed membership states, voluntary leave, and reinvitation are accepted. Implementation: planned.

Retain the `(organization_id, user_id)` key and introduce a dedicated membership-status enum rather than reusing UserStatus. There is no suspension/restoration operation. Leave and administrative removal retain membership and accounting records, clear direct role/group assignments, and revoke affected organization sessions and API keys atomically. Other organizations remain unaffected. Rejoining requires an invitation and explicit new grants; old privileges and revoked credentials are not restored.

Planned leave and administrative membership-removal workflows must preserve the last active direct Owner. Group relationship changes follow their Cedar authorization without an additional last-owner rule. Ownership uses the marked Owner role and active direct membership; names and reserved IDs confer no ownership. Core update services enforce lifecycle and delegation rules. Session renewal, organization switching, machine authorization and sensitive background work must reject inactive memberships. Preserve usage attribution; do not implement removal as a cascading hard delete.

## Invitations

`organization/invitation-service.rs` owns issuance, validation, delivery, and acceptance. DI supplies its repositories, registration and preference services, mailing service, and a reference to AuthService. Management exposes `send_invitation`, `send_invitations`, and `revoke_invitation`. Send owns the create-or-replace decision and queues delivery after its database transaction commits. It calls AuthService for encrypted credentials, OTP delivery, and session creation. AuthService holds no invitation repository and performs no invitation lifecycle operations. Acceptance retains the organization service’s transaction through membership, invitation, and session persistence.

`organization_member_invitations` stores organization-scoped invitation IDs, normalized email, inviter, a PostgreSQL `organization_member_invitation_status` enum (`pending`, `accepted`, `revoked`), expiry, and concrete acceptance/revocation fields. Its compound primary key is `(organization_id, id)`; organization/email indexing supports duplicate checks. No plaintext token or generic timestamps are stored.

Creation, resend, and revocation require `member.invite`; Owner and Admin include that action by default. Listing requires `member.read`. RLS restricts management records to the current organization and action. Core authorizes writes before trusted persistence. New members receive the designated built-in Member role. Organization creation designates the generated Member role in its creation transaction. A persisted role marker keeps that identity stable after renaming; migration backfills existing roles named Member. Deployments that previously renamed or deleted that role must establish the intended designation before issuing invitations.

Invitation links carry authenticated, encrypted claims containing invitation ID, organization ID, normalized recipient email, and exactly seven days of validity. Claims cannot authorize ordinary API calls. The matching pending database record remains authoritative. Active members cannot receive invitations. Sending again to the same normalized recipient atomically revokes any pending invitations and issues one fresh link. An organization-row lock serializes duplicate checks, issuance, resend, and acceptance. Repeated and concurrent sends serialize under the same organization lock; each replacement creates a new identity with seven days of validity, and old links stop working. Expired pending invitations can be resent or revoked.

Opening the same-origin `/api/invitations/open?token=…` validates claims and storage, clears this browser's access/refresh/OTP and previous invitation cookies, sets a dedicated HttpOnly invitation cookie, and redirects to `/invitation`. The response uses `no-store` and `Referrer-Policy: no-referrer`. The token query is removed before request logging. Opening sends no OTP and consumes nothing. Sessions on other devices remain active.

The landing page exposes organization, fixed recipient email, expiry, and signup/signin mode. Continue explicitly requests an email code. Existing email authentication operations independently verify the invitation cookie and bind the OTP to its invitation ID. Confirmation repeats invitation and account checks; missing invitation state cannot fall back to ordinary signup.

Invited signup creates an account and default preferences without a personal organization. Existing-account acceptance signs into the invited organization. A short transaction locks the pending invitation, inserts Member membership or preserves an existing active membership's grants, records acceptance, and persists the organization-scoped session. Acceptance succeeds once, including concurrent confirmations. Invitations remain valid after the inviter loses permission. Disabled accounts/organizations and expired, revoked, or consumed invitations are ineligible. Inactive-membership rejoining remains deferred.

Create/resend return fresh copyable URLs and email admission status. Lists expose no tokens. The simple HTML/plain-text email includes organization, inviter, recipient, link, seven-day expiry, and unexpected-invitation guidance. Mail admission occurs after commit. Admission failure retains the valid invitation and copyable link; resend is explicit. Reference-based email design remains separate until the supplied `.h2d` assets are available.

## APIs and shared queries

The member directory is implemented below. Voluntary leave and administrative removal remain planned. Flat invitation operations are documented in the [API reference](https://github.com/Midwess/compallm/wiki/API-reference#membership-invitations). Authorized read handlers can use scoped repositories directly; writes use Core services.

Member directory pagination uses the shared query contract and PostgreSQL page planner, with scoped filtering before pagination and deterministic identity ordering.

## Remaining rules

Resource retention/transfer and budget behavior on rejoin remain to be settled. Custom invitation grants and inactive-membership rejoining remain deferred. Account/organization deletion has separate retention requirements. Audit evidence covers invitation, acceptance, leave/removal and grant changes without exposing invitation secrets.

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

`Member.role` returns the member's required direct role metadata and requires `member.read` plus `role.read`. `Member.groups` returns all joined groups with ID, name, and description, requiring `member.read` plus `group.read`. PostgreSQL loads these relationships in batches for the page under RLS. Group-inherited roles remain in `effectiveRoleIds`; they are not displayed as additional direct roles.

Members settings presents one direct role in a single-selection picker and group memberships in a separate Groups column. Multiple groups remain visible through the group list. The database and Core entity both enforce exactly one direct role. Direct role replacement uses the operation below; a membership cannot clear its direct role.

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
case-insensitively through typed filters. Group-editor pages request 30; Members settings and omitted API page sizes default to 20. Pages are capped at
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
`group.role.assign/unassign` and the target role's `role.assign/unassign`. Both endpoints must belong to the verified organization. Owner is ineligible for group assignment, including when the actor is an Owner. Groups grant only non-owner roles.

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

## Members settings

Members settings uses the shared data-driven table to virtualize rows while retaining focused/open-editor rows and unsaved row forms. It reads persisted directory pages with server-side name/email search and ordering. It requests 20 members per page, capped at 100 by PostgreSQL, and uses scoped cursors to append the next connection page when scrolling near the section end. Search applies on Enter. The Role filter includes direct and group-inherited grants and requires `role.read` plus `group.read` in addition to `member.read`. PostgreSQL applies it before pagination, and cursors bind to the selected role. Changing the role resets paging and preserves the last submitted search; unsubmitted typing sends no request. Counts show loaded rows until the complete connection has been fetched. Portal requests `members(currentUserFirst: true)` to order the verified caller first before pagination; remaining rows retain the requested order. The flag never bypasses search, role filters, or RLS. Cursors bind to the pinned caller and ordering mode. The caller row has a “This is you” marker. Recoverable failures retain confirmed rows and the last successful cursor; automatic loading pauses until an explicit retry. Obsolete reads are cancelled and late responses are discarded. Concurrent load triggers share one active request, and append results are deduplicated by member identity. The member controller persists direct role replacement through roleAssign and group membership through explicit groupUpdate deltas. Invitations retain their separate management flow. Direct role selection persists through roleAssign. A membership cannot clear its direct role. Ownership transitions for other members require confirmation. Members cannot change their own direct role. Member removal remains unavailable.

Invitation entry and the paginated invitation list use the existing permission render props. The invitation section appears first only when unexpired pending invitations exist. Revoked, accepted, and expired invitations are excluded before pagination. The list displays lifecycle state and expiry, with explicit resend/revoke actions. Member and invitation sections start expanded and can be collapsed independently through keyboard-accessible sticky headers. Collapsed sections do not trigger automatic loads. Invitation scrolling uses its own cursor, loading state, and recoverable error state. Fresh copy links remain in memory after issuance; lists cannot recover an old link. Successful issuance refreshes the list, and mail admission failure leaves its link available.

## Batch invitation entry

The multiline recipient input splits on whitespace, semicolons, commas, and pipes. Each delimiter immediately validates the completed address with Rust-generated email rules. The shared validator requires a dotted domain such as `example.com` and rejects single-label domains and address literals in both individual and batch invitations. Valid recipients are normalized and deduplicated; invalid text remains editable, and the complete list is validated again before submission. `invitationCreateMany` accepts 1–100 recipient inputs in one root mutation. Core repeats validation and authorization and creates the batch in one transaction; a conflicting recipient rolls back all invitation rows. Mail admission happens after commit. Results retain a copyable URL and admission status per recipient. No authentication or uncertain invitation write is replayed automatically.

Members settings allows multiple group memberships. The trigger displays None for an empty selection, but the option list contains only actual groups; users deselect each group individually. Changes send explicit group member additions/removals through the existing authorized group mutations. Confirmed group changes survive a later failure; explicit retry submits only remaining differences. Each confirmed delta updates local member ancestry facts before the next permission check. Uncommitted selections remain editable. Invitation group grants remain separate work.

## Direct role changes

`roleAssign(id: ID!, memberId: ID!)` replaces the member’s required direct role in the verified active organization and returns RolePayload. Group memberships and inherited roles are preserved. Selecting the current role is an authorized no-op. There is no role-unassignment operation.

Role replacement requires `member.read` and `role.read`. Assignment checks `member.role.assign` with the selected role context and `role.assign`; replacement additionally checks `member.role.unassign` and `role.unassign` for the previous role. Only an active direct Owner may grant or remove Owner. Demotion requires another active direct Owner. The last-owner failure is LAST_OWNER/409.

Core `assign_role` authorizes the actual scoped endpoints and owns the short write transaction, including membership persistence and session invalidation. It loads complete membership state and saves under PostgreSQL’s membership lock with an optimistic comparison of the previous assignments. Assignment locks the selected role and the organization’s marked Owner role in identity order. All direct-role writes share the Owner-role lock; concurrent demotions cannot leave the organization without an active direct Owner. When the selected role is already inherited through a group, Core reuses that hydrated role for the new direct assignment so both paths describe the same role. Concurrent membership changes return a conflict instead of overwriting grants. Changed assignments and all affected organization-session version increments commit together; no-ops leave versions unchanged. Other organizations remain unaffected.

Portal’s single-role dropdown submits through the shared Form. Successful assignment reconciles the returned role, active Owner identities, and member permission facts in place. It preserves unchanged member objects, loaded pages, cursors, and scroll position; failed writes retain the draft and require an explicit new selection to retry. Obsolete reads and writes cannot replace current workflow state. Group selections continue to send explicit member additions/removals through groupUpdate.

## Ownership visibility and history

An organization has one marked Owner role and may have several active human members directly assigned to it. Group-inherited authority does not establish ownership or count toward the last-owner check. Owner cannot be assigned to a group. Group construction, rehydration, role replacement, and PostgreSQL constraints reject Owner. The migration removes legacy group Owner links and invalidates affected sessions while preserving direct membership roles.

Ownership read resolvers call the organization repository directly in the active request scope and retain field authorization. The member entity exposes its direct Owner state and checks ownership transitions against the current active Owner identities; the assignment transaction supplies that set after locking the marked Owner role.

The role lookup and collection accept includeUnseen, default false. Direct Owners see every role. Other callers see the Owner role only when includeUnseen is explicitly true and role.read is permitted. Visibility never authorizes delegation: owner changes also require an active direct Owner and the applicable Cedar actions.

The Portal uses default visibility for its sidebar and assignment controls. Unavailable role options are omitted. Ownership confirmation waits for the save result. While pending, repeated confirmation and dismissal are disabled. Success closes the dialog; failure retains the selection for an explicit retry. Cancelling restores the confirmed role. The last Owner has no role-change control. The current member’s direct role is read-only. No automatic write retry is added.

## Single-role persistence

OrganizationMember contains one Role and a collection of groups. Policy snapshots contain a scalar direct role ID plus each group’s role IDs. Groups keep their role collection private and validate the complete collection before construction or replacement. Effective permissions combine the direct role and all joined groups without changing their provenance.

`organization_members.role_id` is required and references `(organization_id, id)`
on `organization_roles`. The `(organization_id, role_id)` index supports direct
assignee queries. The member row contains its only direct role, so creation and
replacement need no role-link insert or delete. Group changes stay independent.
The group-role foreign key includes the role’s Owner marker and a false-only
assignment column, preventing group Owner grants or promotion of a grouped role
to Owner.

The migration refuses existing zero-role or multiple-role memberships for explicit repair. It never selects one role from ambiguous grants. Existing group Owner links are removed with affected-session invalidation; direct roles are preserved.

## Self-role protection

OrganizationMember.assign_role requires the actor identity and rejects a different role when actor and target are the same member. Core RBAC supplies the verified permission’s user ID, so internal callers and GraphQL use the same invariant. The API returns SELF_ROLE_CHANGE/403 without persisting assignments or session invalidation. Re-selecting the same role remains an authorized no-op. Another authorized Owner can change an Owner’s role while preserving the last-owner rule. Portal renders the current member’s role as text and rejects direct controller attempts before sending a mutation.

## Onboarding requirements

`organization_member_onboarding` stores resumable steps, flow type, a frozen settings snapshot, presented sign-in session identities, and one `completed BOOLEAN NOT NULL DEFAULT FALSE` under the membership's compound key. Core sets completed to true only after validating the final step and required saved profile fields. Dismissal preserves incomplete state. Ordinary restricted connections can update progress but cannot write completion.

Existing deployment memberships receive no onboarding row and no automatic onboarding. Signup and invitation acceptance initialize an incomplete row. Reads never initialize records. Explicit manual opening can initialize a legacy member's welcome flow. Progress updates and repeated initialization preserve completion. Role and group assignment do not modify onboarding state.

Personal signup confirms username/avatar, the existing workspace name, optional work, and appearance before celebration. Invited signup omits workspace naming and adds organization welcome/resources. Existing accounts accepting invitations receive welcome/resources and celebration only. Existing registration, personal organization creation, and invited-session selection remain unchanged.

The first onboarding presentation for a newly created account covers the workspace until the user finishes or dismisses it. Later reminders and manual reopening show a popup over the workspace. Existing accounts joining another organization start with the popup. The centered panel can be dismissed while the workspace remains usable. Each unfinished membership is presented once per sign-in session, with manual reopening from Profile settings. Refreshes and navigation do not count as new sessions. Requirements determine completion, not workspace authorization. Core serializes step transitions and completion; repeated completion is idempotent. Final navigation uses the saved destination without changing personal navigation preferences, falling back to Chat when access is unavailable.
