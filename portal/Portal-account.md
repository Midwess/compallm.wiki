![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Account settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Account settings

Account-management actions remain planned. Personal settings cover preferences, profile information, and account management. Profile edits require an explicit save. Signout follows the implemented session revocation and cookie-clearing behavior in [Login](https://github.com/Midwess/compallm/wiki/Login).

The proposed account-deletion flow requires explicit confirmation identifying the signed-in account. The confirmation phrase is `I want to delete <account email>`; deletion cannot proceed until it matches. Opening or cancelling confirmation does not delete data. Account-deletion APIs are not implemented.

Before implementing deletion, resolve owned-workspace handling, last-owner restrictions, retained billing/usage records, external-provider data, recovery or grace periods, and any identity-verification requirement. Account deletion must not implicitly establish a policy for deleting shared organization data.

## Portal integration

The Portal connects the shared settings page at `/:organizationName/settings/:page`, protected by the existing organization session check. The settings entry opens `general`; section navigation uses the root URL controller and supports direct entry, reload, and browser Back/Forward. Settings replaces the workspace shell while retaining the organization controller scope. Back to app returns to organization chat.

This integration is UI-only. The controller supplies empty collections and library defaults without sample records, API calls, persistence, or simulated success. Persisted settings remain read-only; unsupported actions report that settings changes are unavailable. Code appearance uses static syntax samples, and its theme, font, size, and language controls update only the in-memory preview. Reload resets these preview choices. Navigation search remains local. Existing signout delegates to the root authentication controller. Account, organization, permissions, and usage business rules remain unresolved where documented in their feature pages.

## Preference storage and contracts

Decision: accepted. Implementation: planned.

Profile fields remain in `users`; `PATCH /api/users/me` edits the approved user profile fields. Portal preferences belong in a separate `user_preferences` table, with one row identified by `user_id` referencing `users`. Preference updates use a separate resource under `/api/users/me`; the planned read/update methods are `GET` and `PATCH /api/users/me/preferences`.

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

Rust/OpenAPI exports the reusable preference schemas and input constraints into the shared API/TypeScript contract. Portal consumes those generated entities and validation rules rather than redefining them. Descriptions remain in generated JSDoc. Stateful checks remain authoritative on the server, following [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation).

Implementation must specify concrete schema members and allowed values, field defaults, omission/null/reset semantics, update-conflict behavior, and whether particular sidebar entries require organization scope before exposing the corresponding operations. The accepted architecture does not choose these remaining field-level policies. Acceptance requires contract parity between Rust and Portal, validated ownership-scoped writes, preserved unrelated fields, persisted readback, and denial or validation failures without side effects.

## Profile and direct avatar uploads

Decision: accepted. Implementation: planned.

Profile data stays in `users`, edited through `PATCH /api/users/me`. Store the avatar as a nullable absolute delivery-URL string in that table. The stored URL is stable and contains no expiring upload signature; avatar metadata does not require a JSONB object.

The browser uploads image bytes directly to S3-compatible storage. Compallm authenticates the user and issues a short-lived presigned POST authorization containing the upload URL and signed form fields. The signed policy constrains the destination key and includes `content-length-range` so storage enforces the configured size bounds. Declared content type does not prove image validity. Only an authorized upload belonging to the current user may be attached to their profile; the server verifies completion before persisting its delivery URL. Image bytes do not pass through the profile API, and storage calls occur outside database transactions.

Use the concrete `hero::s3::S3Client` from the owned Midwess Hero repository. Extend Hero with reusable presigned POST-policy support returning the destination URL and signed form fields; Compallm supplies avatar-specific limits, keys, and expiration. Hero 1.0.1 currently exposes presigned PUT and multipart helpers, but no POST-policy helper. Its existing `head_object` wrapper only reports existence; metadata verification requires its underlying client or a metadata-returning extension. Publish and consume the needed Hero capability before integrating direct uploads.

Acceptance covers direct browser-to-storage upload, storage rejection outside signed size bounds, expired-policy rejection, ownership and completion checks, stable absolute URL persistence/readback, and failed replacement preserving the current avatar. Rust owns request/response schemas and validation, exported through OpenAPI to Portal.

The exact size/type limits, expiration, profile-field editability and email-change verification, image-processing/publication strategy, avatar removal and abandoned/replaced-object cleanup remain to be specified before implementing those operations. The earlier upload-limit and processing suggestions are not accepted product rules.

## Security and access

Planned account capabilities include reviewing and revoking sessions, managing passkeys, and reviewing and revoking authorized application grants. Passkeys are authentication credentials; authorized applications represent consented application access and remain distinct from personal API keys and organization roles. These capabilities are not implemented.

Before implementation, define WebAuthn registration and verification, credential naming and removal, recovery and last-authenticator protection, sensitive-action reauthentication, and the supported application authorization/consent protocol. Application access must identify the granted scope and support revocation; its interaction with existing sessions and issued tokens requires an explicit contract. Do not infer those security rules from the prototype.
