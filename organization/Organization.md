![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Organization and membership

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization)

## Status

Implementation: Under development.

The following solution is planned; unresolved requirements are listed below.

## Solution

- Provide an organization workspace for members, provider connections, plugins, notebooks, and usage settings.
- Automatically create a personal organization for ordinary first-time signup; invitation signup joins the inviting organization.
- Allow users to join and access other organizations according to those organizations' membership policies.
- Manage membership, administrative permissions, and disabled accounts.
- Restrict access to shared resources according to their owner and sharing settings.
- Keep organization data and credentials separated from other organizations.

## Organization records

Support multiple organizations. First-deployment bootstrap provisions an initial organization from environment configuration; the configuration fields remain unresolved. Ordinary signup creates a personal organization and owner membership atomically. Invitation signup creates only the invited organization membership and no personal organization.

Organizations and memberships omit generic creation/update timestamps. Default membership selection uses the lowest organization ID among eligible active organizations. Signin accepts any active membership.

Organization::new generates its own ID; Role::defaults(organization_id) generates
the initial role IDs and Cedar internally. Creation inserts those roles and assigns the generated Owner record to the creator. IDs and display
names do not establish authority; policies and assignments do. Ownership-transfer
and last-owner safeguards remain decisions for management workflows. Organizations have no separate creator field or creator history. Membership foreign keys cascade on user or organization deletion.

## Local testing workspace

Migration `m20261114_000037_seed_testing_workspace` creates **Compallm org** in debug
builds. Release builds skip its seed data. The migration runs once through the
normal migration chain; restarting the application preserves later edits.

| Email | Full name | Role |
| --- | --- | --- |
| owner@compallm.com | Morgan Hayes | Owner |
| admin@compallm.com | Jordan Blake | Admin |
| emma.wilson@compallm.com | Emma Wilson | Member |
| liam.chen@compallm.com | Liam Chen | Member |
| olivia.martinez@compallm.com | Olivia Martinez | Member |
| noah.patel@compallm.com | Noah Patel | Member |
| ava.nguyen@compallm.com | Ava Nguyen | Member |
| ethan.brooks@compallm.com | Ethan Brooks | Member |
| sophia.kim@compallm.com | Sophia Kim | Member |
| lucas.anderson@compallm.com | Lucas Anderson | Member |

All ten accounts and memberships are active, with verified email and default
preferences. Each account has one direct role. The seed snapshots the initial
Owner, Admin, and Member Cedar policies. Admin manages organization resources
without deleting the organization or assigning the Owner role; Owner-role edits
remain blocked by Core. Members can discover models and use enabled models.
Signin uses the normal email OTP flow; debug builds print accepted codes to the
application log as described in [email login](https://github.com/Midwess/compallm/wiki/Login-email).

Seed identities are fixed positive BIGINT values in the 7000000000000000000 range.
Conflicting emails, usernames, or identities fail the migration instead of changing
existing accounts or grants. Debug downgrade is refused to preserve work created
by these accounts. Use a disposable database when testing migration rollback.

## Permission design

[Permissions and authorization](https://github.com/Midwess/compallm/wiki/Authorization)
defines the accepted Cedar, custom-role/group, and session-version architecture.
Organization settings updates require `&MemberPermission` and `organization.settings.update`, deriving the target organization from that permission. Organization creation requires verified user identity rather than an existing membership; registration retains verified signup authority. Administration endpoints and remaining delegation safeguards are separate work.

## Open questions

See [membership administration](https://github.com/Midwess/compallm/wiki/Organization-members) for operation boundaries and unresolved policies.

- Additional joining mechanisms beyond email invitations remain unresolved.
- Which roles are needed, and what may each role administer, share, and access?
- Do GitHub and GitLab identities follow exactly the same membership rules as email-code identities?
- What initial-organization fields are configured, and which capabilities belong in the first release?

## Consequences

First-deployment bootstrap does not limit the platform to one organization. Personal ownership does not grant access to other organizations; their membership policies still apply.

## Behavior examples

### Personal organization

The system should give each user an organization they own without preventing them from joining other organizations.

#### Example: First-time onboarding
- **WHEN** a user completes authentication and first-time onboarding
- **THEN** the system creates a personal organization owned by that user
- **AND** does not create another personal organization on later logins

### Workspace permissions
The system should enforce configured membership and sharing permissions for organization resources.

#### Example: Unauthorized access
- **WHEN** a user requests a resource outside their granted workspace permissions
- **THEN** the system denies access

## Related pages

- [Product overview](https://github.com/Midwess/compallm/wiki/Product-overview)

## Workspace page

The UI library exports `OrganizationPage` as the organization workspace shell. Consumers provide `OrganizationControllerContext` from the library’s public context module. The controller owns workspace data, selected destinations, and navigation intent. The page composes `MainPage` and sidebar components; child content is supplied by the consumer.

The organization shell has no default content. The portal owns the soft redirect from the organization entry to `/:organizationName/chat`; Storybook does not redirect. New-conversation and conversation-selection actions notify `onOpenChat(conversationId?)`. The portal owns navigation to `/:organizationName/chat` and any conversation identity passed through its router. Organization switching, Settings, signout, search, and resource actions also notify the controller. The signout action reports `onSignOut()`; the portal organization controller delegates it to the root auth controller. Storybook previews use local controllers and no API or browser routing. The portal integrates the shell at `/:organizationName/chat` and redirects `/:organizationName` there after validating the root session. Chat creation and model catalog APIs remain unimplemented.

The workspace label uses `organizationName` from the authenticated session query. The query resolves the current organization name from its record using the verified session's organization ID; an older signed display snapshot does not overwrite a saved rename. Login, renewal, and organization switching still populate signed snapshots from validated membership. Names never determine session identity or authority. Organization profile writes require organization.settings.update, save on blur in Portal, and immediately update the current route while preserving its page, search, and hash. See [organization settings](https://github.com/Midwess/compallm/wiki/Organization-settings).

The portal provides one `OrganizationController` at the `/:organizationName/*` route boundary through the library’s public `OrganizationControllerContext`, wrapping the workspace shell and all child routes. Portal pages access that context through `useOrganizationController()`. The library interface includes `getCurrentOrganization()` and workspace actions; portal implementations own API calls and navigation. Its store is the single source for workspace data; `getCurrentOrganization()` resolves the active organization from that store rather than maintaining another copy. Root auth state supplies verified identity updates. Child navigation and successful identity refreshes preserve the workspace controller; leaving the organization route or changing organization replaces it. Workspace data is not available through organization context on public authentication pages.
