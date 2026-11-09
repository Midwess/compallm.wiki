# Portal session integration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Session integration

## Contract and implementation

The root `AuthControllerContext` owns in-memory identity and authentication-form state. Reusable components receive controller interfaces and never own network transport or persistent credentials. Organization controllers receive verified identity through explicit dependencies. The AuthUser type selects id, userId, organizationId, and organizationName from the generated GraphQL Session type; all identities are strings.

Application transport is unavailable during the [API cleanup](https://github.com/Midwess/compallm/wiki/API-reference). Public authentication pages can render, but code requests, confirmation, signout, and session restoration report unavailable transport without network calls or simulated success. A missing transport is an error, not proof that an existing credential was revoked or a session signed out. Protected organization routes fail closed until a verified identity can be loaded.

## Target integration

The replacement GraphQL operations restore identity, request email challenges, confirm codes, and revoke sessions through Core. Cookie credentials remain HttpOnly and never enter browser storage or URLs. Server capabilities cannot be overridden by UI state.

Concurrent checks share work where appropriate; cancelled or stale responses cannot overwrite newer identity. Authentication failure clears identity; network/state failures remain recoverable errors. Successful confirmation verifies current identity before workspace navigation and a retry must not repeat an already committed confirmation.

Workspace URLs retain the encoded organization name from verified session scope. URL names never select authority. One shared `OrganizationController` wraps workspace child routes and retains its state while child navigation occurs; leaving or changing organization ends that scope.

The accepted [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) requires one authoritative freshness lookup for protected access, current permissions before stale requests execute, automatic cookie renewal, and explicit Bearer refresh. These are requirements for the replacement transport; the Core foundation does not expose an API by itself.
