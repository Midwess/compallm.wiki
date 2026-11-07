![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Account settings

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Account settings

Account-management actions remain planned. Personal settings cover preferences, profile information, and account management. Profile edits require an explicit save. Signout follows the implemented session revocation and cookie-clearing behavior in [Login](https://github.com/Midwess/compallm/wiki/Login).

The proposed account-deletion flow requires explicit confirmation identifying the signed-in account. The confirmation phrase is `I want to delete <account email>`; deletion cannot proceed until it matches. Opening or cancelling confirmation does not delete data. Account-deletion APIs are not implemented.

Before implementing deletion, resolve owned-workspace handling, last-owner restrictions, retained billing/usage records, external-provider data, recovery or grace periods, and any identity-verification requirement. Account deletion must not implicitly establish a policy for deleting shared organization data.

## Portal integration

The Portal connects the shared settings page at `/:organizationName/settings/:page`, protected by the existing organization session check. The settings entry opens `general`; section navigation uses the root URL controller and supports direct entry, reload, and browser Back/Forward. Settings replaces the workspace shell while retaining the organization controller scope. Back to app returns to organization chat.

This integration is UI-only. The controller supplies empty collections and library defaults without sample records, API calls, persistence, or simulated success. Persisted settings remain read-only; unsupported actions report that settings changes are unavailable. Code appearance uses static syntax samples, and its theme, font, size, and language controls update only the in-memory preview. Reload resets these preview choices. Navigation search remains local. Existing signout delegates to the root authentication controller. Account, organization, permissions, and usage business rules remain unresolved where documented in their feature pages.

## Security and access

Planned account capabilities include reviewing and revoking sessions, managing passkeys, and reviewing and revoking authorized application grants. Passkeys are authentication credentials; authorized applications represent consented application access and remain distinct from personal API keys and organization roles. These capabilities are not implemented.

Before implementation, define WebAuthn registration and verification, credential naming and removal, recovery and last-authenticator protection, sensitive-action reauthentication, and the supported application authorization/consent protocol. Application access must identify the granted scope and support revocation; its interaction with existing sessions and issued tokens requires an explicit contract. Do not infer those security rules from the prototype.
