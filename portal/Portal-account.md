![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Account settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Account settings

Account-management actions remain planned. Personal settings cover preferences, profile information, and account management. Profile edits require an explicit save. Signout must preserve the Core session revocation and planned cookie-clearing behavior in [Login](https://github.com/Midwess/compallm/wiki/Login).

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

Decision: accepted. The direct-upload storage foundation and avatar URL fields are implemented; profile editing and the authenticated upload operation remain planned.

Each user has the deterministic object key `users/{user_id}/avatar/asset`, without a file extension. Derive this key from the user ID; no avatar database column or stored full URL is needed. The browser uploads directly to this final object using a signed POST and replaces it on subsequent uploads. Successful uploads are immediately publicly readable. Storage serves the uploaded `Content-Type`, such as `image/png`, so an extension is unnecessary.

Core defines `persistent::storage::user_space::UserSpaceStorage` with one operation: generate avatar upload authorization. The `compallm-storage` crate implements it in `s3::user::S3UserSpace`, sharing a DI-owned `Arc<S3Storage>` with future storage domains. Hero 1.1 signs an exact object key, inclusive size bounds, declared content type, and expiration. Core callers supply these constraints and must derive the user ID from verified authority. Direct upload credentials cannot target another user's key. Storage performs no backend read, completion check, copy, publication, or database write.

The dedicated bucket grants anonymous GET under `users/*/avatar/*`; anonymous listing and writes remain denied. The signed policy enforces size and declared content type. Actual image bytes are not validated before public delivery. Failed uploads leave the existing object in place. An unexpired authorization may be reused to overwrite the same key; concurrent successful uploads follow storage's overwrite behavior.

`S3Storage::public_url` combines a relative object key with the configured public base URL and encodes its path segments, without contacting S3. GraphQL `User.avatarUrl` and `Session.avatarUrl` obtain shared storage through native DI context projections. They return null when storage is unavailable. Each resolution adds an unsigned version query parameter so refreshed identity/profile data fetches the current object despite replacement at the same path. This query parameter provides no authorization. The shared Avatar component handles absent, loading, and failed images with its fallback; a missing object is normal before the first upload. Portal session loading selects this URL and supplies it to profile settings.

Caller cancellation and configured operation deadlines use Hero tokens attached directly to signing futures. Explicit provisioning owns bucket policy and CORS; normal API startup only constructs the shared clients. See [local object storage](https://github.com/Midwess/compallm/wiki/Setup#local-object-storage).

The exact size/type limits, authorization lifetime, editable profile fields, email-change verification, and avatar removal behavior remain to be specified before implementing the authenticated upload operation and profile writes. The storage verification uses fixture limits; those are not accepted product rules.

## Security and access

Planned account capabilities include reviewing and revoking sessions, managing passkeys, and reviewing and revoking authorized application grants. Passkeys are authentication credentials; authorized applications represent consented application access and remain distinct from personal API keys and organization roles. These capabilities are not implemented.

Before implementation, define WebAuthn registration and verification, credential naming and removal, recovery and last-authenticator protection, sensitive-action reauthentication, and the supported application authorization/consent protocol. Application access must identify the granted scope and support revocation; its interaction with existing sessions and issued tokens requires an explicit contract. Do not infer those security rules from the prototype.
