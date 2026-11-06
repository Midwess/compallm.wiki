# Portal session integration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Session integration

## Accepted authorization integration

The [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
and [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions)
require one authoritative session-version lookup on protected access requests and
server-side permission revalidation on mismatch. Custom roles and groups are in
scope. This target behavior is planned; the runtime description below remains the
current implementation until the corresponding tasks land. Access-only bearer
revalidation cannot extend expiration. Cookie renewal stays inside the request.

## Root session state

The library’s `AuthControllerContext` wraps the router and notification host. Pages use `useAuthController()` to access the same stable instance and refresh identity at any time. Its in-memory Zustand store holds the current-user response, with explicit unknown, checking, authenticated, anonymous, and error states. No user data or credentials are persisted in browser storage. A reload restores session state by calling `/api/auth/me` with cookies. Concurrent initial checks share one request, and aborted or stale responses cannot overwrite newer identity state. A refresh that confirms an anonymous session or returns no user clears identity and soft-navigates to `/login`; guest-route checks allow anonymous users to remain on signup or signin. Network and server failures enter the error state without treating the user as signed out.

Each entry to `/` or `/login` rechecks `/api/auth/me` instead of trusting a cached signed-out result. Public authentication routes redirect confirmed users to `/:organizationName/chat`. The organization route waits for a session check before rendering; a 401 redirects to `/login`, while network/server failures show a recoverable check-error state. The `/:organizationName` entry soft-redirects to `/:organizationName/chat`. Organization and chat controllers receive identity from root auth state. The sidebar displays `organizationName` from `/api/auth/me`, which returns the verified session’s signed organization-name snapshot without an organization query. Renames appear after token renewal or a new login. Missing model catalogs and chat APIs are not replaced with fictional production data; their actions report unavailable functionality until supported.

Workspace URLs start with the real organization name, URL-encoded as a single path segment. The portal derives the canonical path from `/api/auth/me`; a route for another name redirects to the signed-in organization instead of changing session scope.

The organization route provides one shared `OrganizationController` through the library’s public `OrganizationControllerContext` around its shell and child outlet. `useOrganizationController()` consumes that context and exposes the library interface, including current-organization information and workspace actions, to all organization child pages. The portal implements the interface and owns API calls and navigation. The controller owns workspace state and derives the current organization from its store. Auth refreshes update verified organization information without clearing workspace resources; child navigation preserves the instance. Leaving the organization route or changing organization ends that scope.

Provider creation is lazy-loaded at `/:organizationName/providers/new` under the
organization shell. A portal-owned controller implements the shared library
contract for choosing presets and editing unsaved configuration. Provider model
catalogs, saving, and upstream testing remain pending backend integration; their
absence is reported without simulating successful operations.


