![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Account settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Account settings

Account-management actions remain planned. Personal settings cover preferences, profile information, and account management. Profile full-name and username edits commit on blur; selecting an image starts its upload. Signout must preserve the Core session revocation and planned cookie-clearing behavior in [Login](https://github.com/Midwess/compallm/wiki/Login).

The proposed account-deletion flow requires explicit confirmation identifying the signed-in account. The confirmation phrase is `I want to delete <account email>`; deletion cannot proceed until it matches. Opening or cancelling confirmation does not delete data. Account-deletion APIs are not implemented.

Before implementing deletion, resolve owned-workspace handling, last-owner restrictions, retained billing/usage records, external-provider data, recovery or grace periods, and any identity-verification requirement. Account deletion must not implicitly establish a policy for deleting shared organization data.

## Portal integration

The Portal connects the shared settings page at `/:organizationName/settings/:page`, protected by the existing organization session check. The settings entry opens `general`; section navigation uses the root URL controller and supports direct entry, reload, and browser Back/Forward. Settings replaces the workspace shell while retaining the organization controller scope. Back to app returns to organization chat.

This integration is UI-only. The controller supplies empty collections and library defaults without sample records, API calls, persistence, or simulated success. Persisted settings remain read-only; unsupported actions report that settings changes are unavailable. Code appearance uses static syntax samples, and its theme, font, size, and language controls update only the in-memory preview. Reload resets these preview choices. Navigation search remains local. Existing signout delegates to the root authentication controller. Account, organization, permissions, and usage business rules remain unresolved where documented in their feature pages.

## Preference storage and contracts

Decision: accepted. Implementation: planned.

Profile fields remain in `users`. Preferences belong in a separate `user_preferences` table keyed by user ID. Planned GraphQL operations keep profile and preference updates separate.

Use focused JSONB columns rather than a general settings document:

| Column | Responsibility |
| --- | --- |
| `navigation` | Default destination |
| `sidebar` | Item visibility, ordering, and collapsed sections |
| `member_display` | Display-name preference |
| `calendar` | First day of the week |
| `theme` | Appearance mode and palette selection |
| `typography` | Interface font configuration |
| `accessibility` | Link underlining and reduced motion |
| `message_composition` | Send shortcut and emoticon conversion |
| `code_appearance` | Code theme and font configuration |

These columns compose reusable Rust schemas such as `Visual`, `ColorPalette`, and `Font`, with shared defaults, validation rules, and invariants. Reuse concrete schemas where their meaning matches; each preference field does not require a separate dedicated type. JSONB is a persistence format, not permission to accept arbitrary unvalidated objects. The code-preview language remains transient preview state.

Core owns the schemas and preference update service. Writes pass through that service to enforce ownership, validation, and applicable business rules. Authorized reads may return directly from the repository without an otherwise empty read service. PostgreSQL owns JSONB serialization, persistence conversions, queries, and atomic partial updates that preserve unrelated preference fields. Profile and preference storage remain separate.

Rust-owned contracts exports the reusable preference schemas and input constraints into the shared API/TypeScript contract. Portal consumes those generated entities and validation rules rather than redefining them. Descriptions remain in generated JSDoc. Stateful checks remain authoritative on the server, following [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation).

Preference groups have the following planned members and defaults:

| Group | Members | Default |
| --- | --- | --- |
| `navigation` | Home destination: chat, models, or providers | Chat |
| `sidebar` | Ordered items with visibility and a default badge style | Providers, Models, Notebooks, Plugins; always show; dot badges |
| `member_display` | Full name or username | Full name |
| `calendar` | First day: any day of the week | Monday |
| `theme` | Visual mode and light/dark palettes | System mode; light and dark palettes |
| `typography` | Interface font family and size | Default interface font and default size |
| `accessibility` | Underline links; reduce motion; pointer cursors | False; true; false |
| `message_composition` | Convert emoticons; send shortcut | True; modifier+Enter |
| `code_appearance` | Code theme choice, font family and size | Follow interface appearance; default code font; 12px |

The interface supports smaller, small, default, large, and larger text sizes; light and pure light palettes; and dark, magic blue, and classic dark palettes. Code supports Linear Dark, Linear Light, and system appearance, with a separate follow-interface option; it uses a theme choice rather than separate palette fields. Code fonts support default and monospace families, and sizes 12, 13, 14, and 16 pixels. The shared `Font` groups family and size. `Visual` groups mode and light/dark `ColorPalette` identifiers where their semantics are shared; supported choices can differ between interface and code. Code appearance can follow the interface appearance, independently of the interface's system mode. Modifier+Enter means Command+Enter on macOS and Control+Enter elsewhere. Sidebar ordering and styling are personal; sidebar preferences have no organization scope and do not grant organization access. Sidebar items can always be shown, shown only when badged, or hidden. Badge style is dot or count. An item with no available badge remains hidden under the badged-only setting. An item can occur at most once; when reading saved preferences, append any missing known items in default order using their default visibility, so newly introduced items appear without replacing the saved order.

Partial updates preserve omitted fields and reject explicit null. Reset explicitly restores the documented default. Concurrent updates to different fields preserve one another; for the same field, the last accepted update wins. Acceptance requires contract parity between Rust and Portal, validated ownership-scoped writes, persisted readback, preserved unrelated fields, and denial or validation failures without side effects.

Before defining the remaining concrete contracts, specify the exact reset representation. These details are not implied by prototype values.

## Profile and direct avatar uploads

Decision: accepted. Core profile updates, upload authorization, authenticated profile reads, and Portal profile integration are implemented.

Core's `user::ProfileService` owns `update_profile` and `generate_url_avatar_url`. Both require current user access and an active user record. The service selects the user from verified session identity; callers cannot choose another user's target. Full names are trimmed and may contain 0–256 characters, including an empty value. Usernames are trimmed, ASCII-lowercased, and must contain 1–256 permitted email-local-part characters; leading/trailing dots and consecutive dots are rejected. Username updates enforce global uniqueness. Email updates are unsupported.

`ProfilePatch` accepts optional full name (`display_name`), optional username, and `avatar_uploaded`, defaulting to false. Omitted values preserve persisted fields. Name-only saves make no storage call. When `avatar_uploaded` is true, the service checks the fixed object exists through S3 HEAD before saving its relative path. A missing upload returns `AVATAR_NOT_UPLOADED`; storage failure prevents the profile write. The check happens outside a database transaction. PostgreSQL atomically changes only supplied fields on the active user row, preserving unrelated fields during concurrent updates. Saves to the same field use the last accepted write. The object check establishes existence at that moment; it does not validate image bytes or lock later object replacement.

The object key is `avatars/{user_id}`, without an extension. `UserStorageSpace::get_avatar_path(id)` defines `/avatars/{id}` as the single source of truth. Storage trims the leading separator for S3 requests; the profile service uses its object-safe path projection and saves the relative path in nullable `users.avatar_path`. An unconfirmed user has null in this column. Never persist a signed upload URL or absolute delivery URL. The added nullable-column migration must be applied before using the updated persistence model.

The browser uploads directly to the final publicly readable object using signed POST authorization. Uploads allow JPEG, PNG, or WebP, with inclusive size bounds of 1 byte–5 MiB and a five-minute lifetime. Hero 1.1 signs the exact object key, declared content type, byte range, and expiration. The filename has no extension; S3 serves its stored Content-Type. Public GET is allowed only under `avatars/*`; anonymous writes and listing remain denied. Upload bytes never pass through the application API. Unexpired authorization can replace the same object more than once, and concurrent successful uploads follow storage overwrite behavior. Actual image bytes are not validated before public delivery.

`compallm-storage::s3::user::S3UserSpace` shares DI-owned `Arc<S3Storage>` clients with other storage domains. Hero tokens propagate caller cancellation and deadlines directly around storage futures. Explicit provisioning owns policy and CORS; API startup constructs clients without provisioning.

GraphQL exposes authenticated `userProfile(id)`, `userProfileUpdate(input)`, and `generateUrlAvatarUrl(input)`. All use shared Payload outputs and native DI projections. Profiles expose ID, full name, username, avatar delivery URL, and email to authenticated users; absent or disabled users return null. Profile repository operations use the middleware-established request context without reapplying restrictions. PostgreSQL permits reads of all user rows and updates only to the current user’s editable profile columns. The public URL comes from the saved relative path and configured public base, without contacting storage. Session.avatarUrl derives the default avatar path without a database read. Both return null when storage is unavailable and add an unsigned version query parameter for cache refresh. Clients must show a fallback while the object is absent, loading, or failed. Avatar removal remains pending. See [API contract](https://github.com/Midwess/compallm/wiki/API-reference#profile-and-avatar-operations) and [local setup](https://github.com/Midwess/compallm/wiki/Setup#local-object-storage).

## Signup names and username uniqueness

Signup derives the initial username from the normalized email local part and
leaves the full name empty. For `alex@gmail.com`, try `alex`, then `alex-gmail`,
then `alex-gmail-2`, `alex-gmail-3`, and onward until available. The suffix uses
the first label of the email domain. Usernames are global and stored in lowercase.
PostgreSQL enforces uniqueness and lowercase storage. Signup uses conflict-safe
insertion so competing usernames can be retried within the account-creation
transaction without aborting it. Default organization labels use the username
when full name is empty. Later username changes return `USERNAME_TAKEN` instead
of automatically adding a suffix.

The username-column migration backfills existing users in ID order with the same
candidate sequence and preserves existing full names. It adds the required column,
lowercase constraint, and unique index. It must be applied before the updated API
runs; email, avatar paths, and existing full names remain unchanged.

## Profile controller

Entering the profile page loads the verified current user's profile through
`userProfile`. Loading, missing, denied, and recoverable-error states are shown
separately. Recoverable load errors support explicit retry. The username is editable; email is queried through its authenticated field and displayed with TextField variant `constant`, without editing, focus, pointer interaction, or Form binding.

React Hook Form owns full-name, username, and file drafts. Full-name and username changes commit on blur;
selecting an image commits that file immediately. No Save button or saved-status
label is shown. Each commit sends only its triggered fields, so an avatar update cannot save a name that has not blurred. Form serializes pending operations and
reconciles returned canonical values only where the draft still matches the
submitted edit version.

The Portal profile controller requests `generateUrlAvatarUrl`, appends every
signed field and then the file to FormData, and POSTs directly to object storage
with credentials omitted. The browser supplies the multipart boundary. Only a
successful upload is followed by `userProfileUpdate` with avatarUploaded true.
The resulting URL updates the confirmed avatar and in-memory current-user state.
Name-only changes send no upload request. The file preview is local and remains
in memory; Form snapshots preserve Blob/File identities.

Failures retain drafts and use the shared toast's explicit Retry action. If upload
succeeds but confirmation fails, retry reuses that completed upload and retries
confirmation without transferring bytes again. A failed upload never confirms
the profile. Account changes and leaving profile cancel requests, discard obsolete
responses, and clear selected files. No work is flushed on unmount. Signed fields
and file bytes are never stored in URLs or persistent browser storage.

## Security and access

Planned account capabilities include reviewing and revoking sessions, managing passkeys, and reviewing and revoking authorized application grants. Passkeys are authentication credentials; authorized applications represent consented application access and remain distinct from personal API keys and organization roles. These capabilities are not implemented.

Before implementation, define WebAuthn registration and verification, credential naming and removal, recovery and last-authenticator protection, sensitive-action reauthentication, and the supported application authorization/consent protocol. Application access must identify the granted scope and support revocation; its interaction with existing sessions and issued tokens requires an explicit contract. Do not infer those security rules from the prototype.
