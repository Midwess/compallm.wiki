# Login architecture

[Home](https://github.com/Midwess/compallm/wiki/Home) → Login

## Contract and implementation

Core implements email challenges, signup/signin, scoped sessions, read-only renewal, organization switching, revocation, compressed CWT issuance, and permission-snapshot validation. The agreed GraphQL restoration exposes email-code requests/confirmation, session identity, explicit Bearer refresh and signout through one endpoint. Portal uses typed Genql selections. The operations and Portal controllers are implemented; Core behavior is preserved. OAuth is planned separately.

## Authentication and scope

Email login accepts valid addresses without an organization-domain allowlist and uses a six-digit emailed code. Signup rejects an existing account before sending email; signin requires an existing active user. Confirmation rechecks authority and uniqueness. Ordinary signup creates the user, personal organization, protected Owner assignment, and first session atomically. Invitation signup creates the user, default preferences, invited Member membership, and invited-organization session without a personal organization. It derives a unique lowercase username from the email and leaves full name empty; username collisions use a domain-label suffix and then numeric suffixes. Username conflicts are retried without aborting the transaction. Ordinary signin selects the lowest-ID active organization membership independently of roles; invitation signin selects the inviting organization.

Independent AuthService entry points use `#[db_context::root]`, which scopes their bodies through the existing DbContext::root() accessor. Signup starts or joins its root transaction. DbContext centrally rejects crossing between root and restricted authority inside a transaction before effects; same-authority work reuses the active transaction. Session invalidation uses `#[db_context::current]` to retain its caller’s root transaction and commit together with authority changes. Credential, session and membership checks remain required before effects.

Each session belongs to one user and organization. Signed access and refresh CWTs embed Session, including its identity, organization-name snapshot, and u32 authorization version. Only access credentials carry the bounded permission snapshot. Store session state rather than signed credentials; organization names never establish authority.

An encrypted OTP challenge can confirm a code but cannot authorize protected user operations. Public email-code requests, OTP confirmation, user access, and explicit refresh require distinct credential handling. Shared middleware populates separate verified credential slots. Resolvers require the appropriate slot before effects; Core authorization remains authoritative on internal entry points.

## Renewal and delivery

Access credentials expire after the configured short lifetime; refresh credentials remain usable for 30 days from issuance. Successful read-only renewal issues another refresh credential without updating session activity or incrementing authorization versions. Revoked or foreign sessions cannot renew. Organization switching validates target membership and conditionally saves the changed scope before returning credentials.

The browser adapter uses secure HttpOnly access/refresh cookies. Token delivery is an explicit transport choice returning credentials without changing cookies. Cookie mode returns timing metadata without secrets. Origin protections, Bearer precedence, credential size limits, and unavailable-state handling follow [browser sessions](https://github.com/Midwess/compallm/wiki/Login-session).

Protected requests check the primary session version once before business effects. Matching snapshots are reused; stale cookie authority renews with valid matching refresh authority, while stale Bearer access requires explicit refresh. The session request integration is implemented; public authentication mutations now use the same request boundary. See [authorization sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions).

Signout revokes only the selected session through Core. Cookie delivery clears credentials only after the operation succeeds. Portal changes identity only after confirmed server success; transient failures remain retryable.

## Responsibilities and open contracts

Core organizes authentication under `authentication` and organization permission checks under `authorization`. Core owns identity, memberships, sessions, and business validation. PostgreSQL owns scoped reads, conditional writes, and concurrency guards. Axum and GraphQL own transport and verified request context. Portal owns form state, cancellation, and navigation; components cannot grant access.

The [GraphQL transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport) defines operation/error contracts and enforces a generic single-root mutation limit at the endpoint. Provider discovery visibility and Cedar business operations remain separate. OAuth linking and single-use OTP enforcement remain separate decisions. Passkey management uses the purpose-bound, three-minute restricted grant described in [Passkeys](https://github.com/Midwess/compallm/wiki/Login-passkeys). See [application API](https://github.com/Midwess/compallm/wiki/API-reference), [email login](https://github.com/Midwess/compallm/wiki/Login-email), and [authentication integration](https://github.com/Midwess/compallm/wiki/Login-interface).

## Invitation authentication

[Membership invitations](https://github.com/Midwess/compallm/wiki/Organization-members#invitations) use a separate seven-day encrypted credential and HttpOnly cookie. Opening a link clears this browser's login cookies and redirects without consuming the invitation or sending mail. Continue requests the existing signup/signin email challenge for the fixed recipient. OTP claims bind to the invitation ID; confirmation verifies both credentials and the pending row. Ordinary confirmation rejects an invitation-bound OTP when its cookie is absent. Invalid invitation state never selects ordinary signup.

Single-use acceptance and the organization-scoped session commit together. Existing memberships retain their grants; other organization memberships and sessions remain unchanged. After confirmation, composed cookie delivery clears invitation/OTP state and sets normal session cookies. Cookie-based reads and writes retain Origin checks.

## Post-authentication onboarding

Authentication returns a usable organization session before Portal presents onboarding. Ordinary signup initializes personal onboarding in its existing account/organization transaction. Invitation acceptance initializes the corresponding new-account or existing-account flow in its acceptance transaction. Onboarding never creates another personal organization and unfinished onboarding does not block workspace access. See [member requirements](https://github.com/Midwess/compallm/wiki/Organization-members#onboarding-requirements).

## Passkey integration

[Passkeys](https://github.com/Midwess/compallm/wiki/Login-passkeys) defines the optional security step after signup and invitation OTP verification, discoverable passkey signin, credential management, restricted reauthentication grants, GraphQL contracts and RP configuration. The implementation requires its migrations before deployment; existing email login remains available.
