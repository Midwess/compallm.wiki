# Organization settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Organization](https://github.com/Midwess/compallm/wiki/Organization) → Organization settings

## Profile contract

Organization name and avatar management are implemented in Core, GraphQL, and Portal. Profile reads are public and expose only ID, name, and the avatar delivery URL. Missing or disabled organizations return null. The `canUpdateProfile` field is false for anonymous callers or callers without settings-update authority over that organization; authentication and authority-service failures remain errors.

Core `organization::profile_service::ProfileService` checks `organization.settings.update` through verified `MemberPermission` before storage or database effects. The target ID comes from that active organization authority, never a client-selected write target. The existing name-update entry point delegates to the same profile rules. Names are trimmed and contain 1–63 ASCII letters, digits, or hyphens. Status remains lifecycle-owned.

Updates accept optional name and `avatarUploaded`, default false. Omitted fields preserve persisted values. Name-only saves skip S3. Avatar confirmation performs HEAD against the fixed organization object outside a database transaction; a missing upload or storage failure prevents the profile write. PostgreSQL changes supplied fields atomically and requires an active organization row. Concurrent writes to different fields preserve one another; the last accepted write to the same field wins. This profile slice uses no revision argument.

## Storage and direct upload

`organizations` retains ID/name/status and adds nullable `avatar_path TEXT`. The migration adds no generic timestamps and must be applied before using the updated persistence model. Store `/avatars/<organization-id>` only after confirming the upload. Never save full URLs or signed authorization in the database.

Core's organization-storage contract is implemented by `compallm-storage::s3::org::OrgStorage`. It shares the existing DI-owned `Arc<S3Storage>` with user storage. Both domains use the same Core path builder and avatar types. Organization IDs and user IDs are globally distinct, so both use the public `avatars/` prefix safely.

The browser uploads directly to `avatars/<organization-id>` with no file extension. Core authorizes JPEG, PNG, or WebP, inclusive 1 byte–5 MiB, for five minutes. Hero signs the exact key, declared content type, size bounds, and expiration. Successful uploads become publicly readable immediately, with S3 serving Content-Type. Actual image bytes are not validated before publication. Upload authorization is reusable until expiration; later successful uploads overwrite the same key. No application endpoint receives file bytes.

The shared storage client signs requests and performs HEAD with Hero cancellation tokens attached directly to the futures. `S3Storage::public_url` combines the saved relative path with deployment configuration without contacting storage. Avatar URLs use the same fallback and cache-refresh behavior as user avatars. Public reads grant no upload permission.

## GraphQL and Portal

`organizationProfile(id)` returns an optional OrganizationPayload with `node { id name avatarUrl canUpdateProfile }`. `organizationProfileUpdate(input)` and `generateOrgAvatarUrl(input)` require verified active-organization authority and return shared Payload outputs. Generated Rust/Genql validation supplies the frontend rules. See the [API guide](https://github.com/Midwess/compallm/wiki/API-reference#organization-profile-operations).

Organization Info loads authoritative profile data. Name edits save on blur; selecting a logo uploads it directly and confirms the avatar path. The page has no Save button or saved-status label. The organization URL combines the current website origin with the saved name; it opens in a new tab and can be copied. Read-only members can view the profile without submitting writes. Loading, missing, denied, and retryable-error states remain distinct.

Failed writes retain drafts and support explicit retry. If upload succeeds but confirmation fails, retry reuses that upload. Form reconciliation preserves newer edits and unblurred names. Leaving the page, changing organization, or changing user cancels requests and ignores stale results. File drafts and signed fields remain memory-only.

After a saved rename, Portal updates workspace identity and replaces only the organization segment of the current URL, preserving the page, search, and hash. Future settings navigation uses the new name. Session and active-organization queries read the current organization record rather than returning an older signed-name snapshot. Verified IDs continue to determine authority; no token or session is mutated by those reads.

## Deferred settings

Time & region is hidden. Announcements, fiscal reporting, deployment-region presentation, organization default navigation outside onboarding, and sidebar defaults need separate contracts.

There is no separate editable slug or old-slug redirect contract. Independent slug routing, revision-checked settings documents, message acknowledgement, avatar removal/cleanup, deletion, and audit remain separate work. The profile implementation does not establish those business rules.

## Onboarding settings

`organization_onboarding_settings` stores one settings document per organization. It contains a welcome message, ordered useful links, final destination (Chat, Models, or Providers), nullable artwork color, and full-name/avatar requirements. Color accepts six-digit hex; clearing it restores the default artwork. Both requirements default to false.

Reading management settings requires `organization.onboarding.read`; writes require `organization.onboarding.update`. New Owner and Admin policies grant both. Migration grants both to marked Owners and unchanged built-in Admin policies without identifying roles by name or replacing customized policy source. Affected direct and group assignees receive authorization-version invalidation.

Portal saves valid text on blur and switches, destination, and color on change. Failed writes retain drafts and expose explicit retry through Form. The preview above the controls uses confirmed saved settings and has independent navigation; its actions do not change profiles, analytics, or onboarding progress.

Signup or invitation acceptance initializes onboarding atomically with membership and snapshots settings. Later settings changes apply to new flows only. Required full name and uploaded avatar apply only to accounts created through invitation signup. Existing accounts accepting invitations are exempt. The fallback initial avatar does not satisfy an uploaded-avatar requirement. Ordinary profile editing retains its own optional fields.

See [onboarding lifecycle](https://github.com/Midwess/compallm/wiki/Organization-members#onboarding-requirements).
