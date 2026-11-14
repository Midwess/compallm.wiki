# Portal session integration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Session integration

## Contract and implementation

The root `AuthControllerContext` owns in-memory identity and authentication-form state. Reusable components receive controller interfaces and never own network transport or persistent credentials. Organization controllers receive verified identity through explicit dependencies. The AuthUser type selects id, userId, organizationId, and organizationName from the generated GraphQL Session type; all identities are strings.

The agreed restoration uses Query.session and the six authentication mutations in the [transport contract](https://github.com/Midwess/compallm/wiki/GraphQL-transport). Controllers author Genql object selections checked with generated QueryGenqlSelection/MutationGenqlSelection. One consumer-owned client sends same-origin credentials and supports per-request abort signals. It handles HTTP failures and GraphQL execution errors/partial results through safe error codes/status; it never retries writes automatically. The integration is implemented and tested with mocked transport; no backend startup or migrations are required.

## Authentication integration

GraphQL operations restore identity, request email challenges, confirm codes, and revoke sessions through Core. Cookie credentials remain HttpOnly and never enter browser storage or URLs. Server capabilities cannot be overridden by UI state.

Concurrent checks share work where appropriate; cancelled or stale responses cannot overwrite newer identity. Authentication failure clears identity; network/state failures remain recoverable errors. Successful confirmation verifies current identity before workspace navigation and a retry must not repeat an already committed confirmation.

When a verified browser session contains an invalid authorization snapshot, the server clears its access and refresh cookies. The Portal clears its in-memory identity and returns to sign-in. The session is not revoked by a read. A denied action and temporary authorization service failures do not sign the user out.

Workspace URLs retain the encoded organization name from verified session scope. URL names never select authority. One shared `OrganizationController` wraps workspace child routes and retains its state while child navigation occurs; leaving or changing organization ends that scope.

The accepted [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) requires one authoritative freshness lookup for protected access, current permissions before stale requests execute, automatic cookie renewal, and explicit Bearer refresh. These are requirements for the replacement transport; the Core foundation does not expose an API by itself.

Keep the existing signup/signin entry and confirmation routes, email normalization, automatic complete-code submission, resend deadlines from server lifetime metadata, and workspace navigation after identity verification. Deduplicate concurrent identity checks; abort stale form/session work and discard late responses. Confirmation retries after a successful commit retry identity loading rather than submitting the code again. Signout cancels pending identity work and clears state only after revocation succeeds. Authentication/expired-challenge failures become anonymous/inline feedback; transport/storage errors remain recoverable. Keep credentials and OTP codes out of URL/browser storage; confirmation routes may retain non-secret email and timing hints.

Provider creation/testing, settings persistence and other previously offline features retain their existing behavior. This work restores the API capabilities that were mounted before cleanup; it does not turn former documentation-only provider declarations into business operations.

## Permission controller lifecycle

One Portal PermissionController belongs to the verified session, user, and active
organization. The workspace supplies its stable instance through the public
PermissionControllerContext and its CASL Ability through PermissionAbilityProvider.
Zustand stores per-check loading/allowed/denied/error states; CASL stores only
server-approved exact action/resource/context keys. Controllers receive this
interface explicitly when they need guarded loading or submission.

Workspace entry preloads organization checks. First-use resource checks are
batched and deduplicated; up to 100 are sent per query. Successful allow and deny
results remain cached across child navigation. There is no automatic background
refresh. Failed requests can be retried explicitly without retrying writes.
Permission changes made elsewhere may leave the UI stale until a new workspace
lifecycle or page reload; backend freshness and Cedar checks remain authoritative.

Leaving the workspace clears the cache and Ability, aborts requests, and resolves
pending consumers without publishing late results. Session, user, or organization
changes create a new controller. Organization display-name changes alone do not
change authority or reset the cache. Denied writes preserve drafts and follow the
existing safe API error path.
