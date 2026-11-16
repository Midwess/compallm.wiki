# Application API

[Home](https://github.com/Midwess/compallm/wiki/Home) → Application API

## Contract and implementation

The application API uses a Rust-owned GraphQL schema with Juniper and its Axum integration. Core owns business rules and Cedar authorization; PostgreSQL owns SeaORM queries and persistence. Follow the [GraphQL guidelines](https://github.com/Midwess/compallm/wiki/GraphQL-guidelines).

Implementation: Rust input/output types and the authenticated `POST /api/graphql` session query are implemented. The previous REST endpoints, controllers/middleware, generated network clients, and generation toolchain are removed. Email-code requests/confirmation, explicit Bearer refresh and signout are restored as six fields under Mutation.authentication alongside Query.authentication.session. Organization role/group creation and metadata get/list operations are implemented; Portal loads their summaries. Role/group metadata and policy editing, group assignments, and permission-aware Portal administration are implemented. Broader membership administration remains pending. Provider management and catalog operations remain pending. Core authentication, session/token behavior, domain validation, persistence, and offline component previews remain. Portal authentication and session controllers use typed Genql selections for those operations.

## Current user authority

The flat `me` query requires verified current user access and returns `MePayload`.
Select `node { id sessionId organizationId cedarSource cedarEntities }` as needed.
Identity and organization scope come from verified access. `cedarSource` returns
the user's complete effective Cedar source from that access snapshot.
`cedarEntities` is a JSON string containing the verified principal and its
organization, role, and group ancestry. The source and entity fields resolve only
when selected; they expose no credential or other user's policy source.

Portal fetches these fields once per workspace lifecycle and evaluates UI checks
in its Cedar worker. The query makes no business writes. It does not accept
permission checks or return per-control decisions. Protected operations continue
to authenticate and authorize independently; browser decisions grant no authority.
See [Portal session integration](https://github.com/Midwess/compallm/wiki/Portal-session#permission-controller-lifecycle).

## Profile and avatar operations

`userProfile(id: ID!)` requires verified user access and returns an optional `UserPayload`. Active users expose `node { id displayName username avatarUrl email }`; absent or disabled users return null. Any authenticated user can read another user’s email. Account status and stored object paths are not GraphQL fields. Reads query the repository directly through the middleware-established request database scope and perform no writes. Profile updates and personal preference reads and writes use the same middleware-established request RLS context.

`userProfileUpdate(input: UserProfileUpdateInput!)` requires current user access and returns `UserPayload`. `displayName` is optional, trimmed, and limited to 0–256 characters; an empty string clears the full name. `username` is optional, trimmed, ASCII-lowercased, and globally unique, with the Rust-exported 1–256-character format constraints. `avatarUploaded` defaults to false. Omitted fields preserve persisted values; explicit null is rejected. When avatarUploaded is true, Core verifies the user's fixed object exists before saving `/avatars/<id>` to users.avatar_path. The operation cannot update email. A conflicting username returns `USERNAME_TAKEN` with status 409 without changing other supplied fields. Missing avatars return a safe GraphQL error with code `AVATAR_NOT_UPLOADED` and status 409; denied accounts return `FORBIDDEN`, invalid inputs return `BAD_USER_INPUT`, and storage/persistence failures return `SERVICE_UNAVAILABLE`.

`generateUrlAvatarUrl(input: ImageUploadInput!)` requires current user access and returns `AvatarUploadPayload` with `node { url fields { name value } expiresAt }`. Input mediaType is JPEG, PNG, or WEBP; size must be 1–5242880 bytes. Core issues a five-minute signed POST restricting the key to `avatars/<verified-user-id>`, content type, and the same size bounds. expiresAt is Unix seconds encoded as a string. Send every form field unchanged and append the file last; let the browser set the multipart boundary. The upload goes directly to public object storage. On success, call userProfileUpdate with avatarUploaded true. Upload authorization is sensitive bearer material and must not be logged or retained in browser storage.

Portal profile settings load the current user through userProfile. Full-name and username changes commit on blur. Selecting a file obtains upload authorization, transfers bytes directly, and confirms the avatar through userProfileUpdate. Only triggered fields are submitted. Recoverable failures retain drafts; explicit confirmation retries reuse a completed upload. Email remains read-only.

`S3Storage::public_url` combines a relative key with the configured public base without contacting S3. User.avatarUrl resolves the saved key; Session.avatarUrl derives the default key. Native FromContext projections borrow shared storage from DI. URLs are null when storage is unavailable and include an unsigned version parameter to refresh replaced objects after a new profile/session read. Before the first upload the object may be absent; clients handle image loading/failure with a fallback. See [profile architecture](https://github.com/Midwess/compallm/wiki/Portal-account#profile-and-direct-avatar-uploads).

## Organization profile operations

`organizationProfile(id: ID!)` is public and returns an optional OrganizationPayload. Active organizations expose `node { id name avatarUrl canUpdateProfile }`; absent or disabled records return null. The capability field evaluates organization.settings.update for the caller's verified active organization and returns false for anonymous or unprivileged callers. Profile reads make no writes.

`organizationProfileUpdate(input: OrganizationProfileUpdateInput!)` requires organization.settings.update. Input accepts optional name and avatarUploaded (default false), rejects explicit null, and preserves omitted fields. Names are trimmed and limited to 1–63 ASCII letters, digits, or hyphens. Core verifies the fixed object exists when avatarUploaded is true, then atomically saves only supplied values to the active organization. No client organization ID, object path, URL, or revision is accepted. The result is OrganizationPayload with canonical saved fields.

`generateOrgAvatarUrl(input: ImageUploadInput!)` requires the same permission and returns AvatarUploadPayload with `node { url fields { name value } expiresAt }`. Rules match user avatars: JPEG/PNG/WebP, 1 byte–5 MiB, five minutes. The exact object is avatars/<verified-organization-id>. Browser multipart upload uses every signed field unchanged and appends the file last; only a successful upload is followed by profile confirmation. No file bytes pass through the API.

Failures retain native GraphQL errors with safe extensions: FORBIDDEN/403, NOT_FOUND/404, BAD_USER_INPUT/400, AVATAR_NOT_UPLOADED/409, or SERVICE_UNAVAILABLE/503. Storage calls stay outside database transactions. The saved relative avatar path is converted to its public URL through shared DI configuration.

Session.organizationName and the authenticated organization query resolve the current organization record by verified ID, so name changes survive session reload without a token-renewal write. Portal replaces the name segment of its route after a successful save and preserves page, query, and hash. See [organization profile architecture](https://github.com/Midwess/compallm/wiki/Organization-settings).

## Rust-owned schema and one generation command

Define GraphQL objects, inputs, queries, mutations, and resolvers under `api/src/graphql`. The schema file is generated from Rust; it is never maintained independently. Frontend operation documents select the fields each consumer needs rather than redefining the schema.

The type foundation uses Juniper 0.18 and juniper_axum 0.4 with optional default features disabled and keeps GraphQL dependencies in the API crate. Mutation inputs are separate Rust `GraphQLInputObject` structs deriving Validify. Shared email-code request/confirmation shapes reuse `EmailInput` and `EmailCodeInput`; cookie delivery is the default and token delivery must be explicit. Delivery is nullable in GraphQL with the Rust-owned COOKIE default; Validify rejects explicit null, preserving omission through Juniper input coercion. Call `validify()` after GraphQL coercion and before invoking Core: deriving the trait does not execute it. Use the existing Rust email parser and normalization; confirmation trims the six-ASCII-digit code. Never trace submitted input values or derive Debug on credential inputs.

Output objects project Core entities or safe metadata through `From` conversions and explicit field resolvers. IDs serialize as strings. Public identity projections expose only identity/display fields; provider projections initially contain safe metadata rather than connections, headers, credentials, or costs. Session output contains scoped identity, not token material or permission source. These objects do not prove authorization: future operation resolvers must establish actual resource scope and permissions before returning them.

The initial HTTP integration mounts `POST /api/graphql` with the authenticated `authentication.session` query, private verified request context, primary session freshness, cookie renewal, and explicit Bearer rejection semantics. See [GraphQL HTTP transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport) for the initial scope, delivery rules, limits, and verification contract. Provider management and catalog operations remain separate work.

The single `cargo run -p compallm-api -- generate` entry point is implemented. It exports Juniper SDL and Rust-owned validation JSON Schema, invokes the local Genql CLI with `--schema schema.graphql --output graphql --sort`, emits shared Zod validators and entry guards, and builds `@compallm/contract`. Validify inputs use a focused ExportValidation derive backed by Schemars; custom validators have explicit metadata and browser mappings. Only actual GraphQL inputs are registered for validation export. Auth and provider input definitions and safe catalog objects are registered in the schema without adding operations. Provider inputs derive the same Validify/ExportValidation rules used by browser forms; there is no parallel API contract DTO tree or retained TypeScript API snapshot.

See [shared validation](https://github.com/Midwess/compallm/wiki/Portal-validation) for generation ownership, supported-rule handling and verification. The command never starts the app, accesses the database, runs migrations, or publishes Wiki pages. The generated catalog types describe contracts only; catalog queries and provider writes remain unavailable. Generated artifacts are checked in and verified by CI; runtime input and operation definitions remain Rust-owned.

API model types are generated exclusively by Genql. Validation generation emits runtime rules and inferred form-value aliases, not a second set of API interfaces. Its schema-compatibility gate checks every registered definition and rejects metadata absent from SDL. All consumers use generated GraphQL types or local UI projections derived from them. The contract/preview export and obsolete response wrappers are removed. A concrete query-root metadata adapter registers named contract types in the same schema used by generation and introspection; Query and Mutation expose authentication and organization operation objects. Authentication owns its session query and six mutations; organization owns role/group query and mutation objects. ContextTokens preserves positive u32 JSON-number precision with an explicit Genql number mapping. See [type ownership](https://github.com/Midwess/compallm/wiki/Portal-validation#type-ownership).

## Frontend query authoring

Genql generates TypeScript schema models, selection/argument types, result inference, query builders and client runtime from the Rust-exported SDL. Controllers select the needed fields using typed objects; they do not maintain operation strings or call generated per-operation SDK functions. Schema changes require regeneration; changing a valid field selection does not. TypeScript checks the selection and its inferred result against the generated schema. Preserve string IDs and descriptions in generated JSDoc.

```typescript
import { createClient, type QueryGenqlSelection } from '@compallm/contract/graphql'
const client = createClient({ url: '/api/graphql' })
const selection = {
  authentication: { session: { id: true, userId: true, organizationId: true, organizationName: true } },
} satisfies QueryGenqlSelection
const result = await client.query(selection)
```

Require `satisfies QueryGenqlSelection` (or the corresponding mutation selection type) on controller selections. Genql's generic client methods alone can accept extra properties through TypeScript structural typing; explicit satisfies checks reject unknown nested fields without widening the inferred result. Do not use type assertions to suppress selection errors.

Portal uses this same client pattern for authentication. Controllers own loading state, cancellation, errors and business flow; Zod still validates application input constraints beyond GraphQL typing. Query builders do not authorize access or validate responses at runtime. Keep network configuration in the consumer and credentials outside generated code and browser storage. The endpoint accepts single JSON POSTs; do not enable Genql transport batching or subscriptions without their contracts.

The single Cargo command runs Genql locally against SDL without endpoint introspection or server startup, then builds the shared package. Remove obsolete GraphQL Code Generator plugins, typed-document artifacts, and the sample operations file. Generated relative imports must work in the shared package's ESM output. Verify generation from missing files, deterministic repeat output, valid/invalid field selection diagnostics, and existing consumer builds. Genql generation and the endpoint-file move are implemented. Missing artifacts regenerate byte-identically, ESM package imports execute, and explicit satisfies checks reject invalid selections. The restored Portal authentication flows use this client; a playground and broader management operations remain separate work.

## HTTP composition

The application hook before_routes registers POST /api/graphql explicitly with body limits and shared HTTP request handling. HTTP modules separate header parsing, cookie delivery, lazy authentication, lazy organization authorization and context assembly. Middleware installs request-local state without reading credentials; the first request for a credential parses and verifies it, and requiring user access also checks freshness. Concurrent consumers share each result within the request. Authorization prepares organization-bound MemberPermission lazily from verified, fresh user access. Constructing the context does not verify credentials, evaluate Cedar, query storage, or reject public operations. Every request enters a fresh DbContext, and authorization middleware attaches the lazy membership loader. Authentication operations use AuthenticationContext::execute to enter a separate trusted scope and then restore the restricted handler context. Missing or invalid credentials and policy preparation failures remain errors when a consumer requires them. Business services remain responsible for permission decisions. See the [transport contract](https://github.com/Midwess/compallm/wiki/GraphQL-transport).

The authentication middleware owns shared service, database and cookie settings. Each request shares one authentication context containing its headers, credential caches and verified-user cache; the user projection borrows that same context. The Axum route in api/src/app.rs assembles GraphqlContext with the existing DI reference. The endpoint at api/src/graphql/endpoint.rs accepts that context and bounded JSON, enforces one nested business mutation per request, and executes Juniper. Shared strict authentication remains available to ordinary protected HTTP routes; cookie response handling stays in the shared HTTP boundary.

## Resolver dependencies

DI owns and constructs the shared Core services once. Expose the existing `Di` and its mailing-worker dependency from the API library so HTTP delivery and GraphQL can reference that same container. Axum supplies `&Di` as an extension and the schema as handler state. The route constructs GraphqlContext directly from the permanent DI reference and the separate middleware-produced request values; caller identity is never stored in DI or the schema.

Resolvers request individual dependencies through Juniper's native `#[graphql(context)]` parameter attribute. Implement `FromContext<Di> for AuthService` to borrow the initialized service, and `FromContext<GraphqlContext> for AuthService` to delegate to DI. Project verified user access, authentication information, cookie delivery and authorization independently. Authorization shares verified user access; requiring it marks the same authentication state consumed so existing renewal behavior applies. Credential accessors reject the wrong kind. Resolvers and domain functions receive only the service/access types they need; they do not receive DI, call global DI, or construct services. The session resolver requires verified user access and performs no service lookup or additional freshness read.

```rust
impl FromContext<Di> for AuthService {
    fn from(di: &Di) -> &Self { di.auth_service() }
}

// Inside authentication/query.rs:
pub struct Query;

#[graphql_object(name = "AuthenticationQuery", context = GraphqlContext)]
impl Query {
    async fn session(#[graphql(context)] user: &UserContext) -> Result<Session, Error> {
        Ok(user.require().await?.access().session.clone().into())
    }
}
```

FromContext is an infallible synchronous borrow, not a resource factory or authentication guard. Dependencies retain their owner's lifetime: shared services use the existing permanent DI lifecycle; request-local values stay in the request context; operation-local resources stay in the business operation. Projection does not require extra copies or a separate dependency registry. Each resolver checks its required credential slot before business effects. Concurrent requests keep independent identity.

Keep authentication operation implementations under `api/src/graphql/authentication` and Core authentication under `libs/core/src/authentication`; authorization remains a separate domain. Keep operation implementations in their domain modules. Shared schema roots expose domain Query and Mutation objects through `#[graphql_object]` implementations. Each domain uses query.rs, mutation.rs, type.rs, and input.rs for operation structs, entity field implementations, and inputs. Authentication resolvers remain in their domain; use EmptySubscription while realtime delivery remains absent. Inputs derive GraphQLInputObject and Validify, enums derive GraphQLEnum, and output wrappers use graphql_object. Call Validify explicitly before Core; Core owns business invariants/resource authorization and PostgreSQL owns SeaORM access. Queries and nested fields perform no business writes. Request-local loaders remain scoped by caller and organization.

The Juniper foundation and DI service projections are implemented. Verification covers mock-backed authentication and renewal behavior and concurrent identity isolation, with compilation/Clippy/format checks. Provider management/catalog operations, organization switching, and broader Cedar enforcement remain pending. Juniper is selected for current maintainer activity and explicit typed context; repository popularity is not a correctness or performance guarantee.

## Authorization and delivery

Implemented [Cedar-to-RLS data protection](https://github.com/Midwess/compallm/wiki/Authorization-row-security) allows protected repository reads through a scoped database context carrying evaluated Cedar authority. PostgreSQL policies enforce row visibility before pagination and counts; service operations retain Core Cedar checks. The PostgreSQL adapter applies cached settings on guarded pooled connections and transaction-local settings inside explicit transactions. Role/group creation and metadata reads use this boundary; editing, member assignment, and additional resource integrations remain separate work.

Shared Axum route middleware supplies verified user access claims and organization scope through request extensions; the GraphQL adapter constructs a typed request context. The shared middleware is implemented and contains no GraphQL dependency. Public email-code requests, OTP confirmations, access requests, and explicit refresh require distinct verified credential slots, checked by their resolvers. Core services remain authoritative on direct and nested entry points; schema guards cannot replace them. A future Core checker requires a verified actor, typed action and actual scoped resource; it must fail closed on evaluation diagnostics, enforce before effects and avoid duplicate service-level checks in private helpers. Resource-to-action contracts and enforcement on all business entry points remain planned.

The middleware runs after authentication and shares verified user access rather than cloning the snapshot at context construction. It neither authenticates again nor selects GraphQL operations; missing identity and verification failures remain available to the consumer. AuthorizationContext prepares MemberPermission only when required, and carries no permission decision. Core checks must bind verified user, role/group relationships and the action to the actual scoped resource. Creation targets the trusted parent organization; individual operations target the loaded resource; lists enforce visibility and scope before pagination. Missing grants, foreign scope, malformed policies and Cedar evaluation diagnostics fail closed. Private helpers can reuse an established decision; public session/authentication operations retain their own credential contract. Resource-to-action contracts, machine actors, and integration into all business services remain open.

For performance, use the existing one-lookup freshness path and verified snapshot. Prepare Cedar policies and entity data lazily on the first check and reuse them within a request. Any later bounded shared cache must key verified policy content and schema compatibility; never cache session freshness or authorization decisions across requests. Measure query counts, parse/evaluation costs and latency before asserting budgets.

Preserve the signed permission snapshot, authoritative session-version lookup, automatic cookie renewal, explicit Bearer refresh, Origin protection, and secret-free cookie-mode responses. Keep writes and affected-session invalidation atomic. Resolve combined authority-changing mutations, safe retry behavior, error mapping, scalar coercion, input normalization/export, pagination adapters, and execution budgets before exposing operations.

See [session contracts](https://github.com/Midwess/compallm/wiki/Authorization-sessions), [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation), and [provider configuration](https://github.com/Midwess/compallm/wiki/Provider-contract).

## Membership invitations

All GraphQL fields are flat roots. `invitations(first, after)` returns `InvitationConnection`, defaults to 20, and caps pages at 100. It requires `member.read` and binds cursors to actor/organization. Select `edges { cursor node { id organizationId email inviterId status expiresAt } }` and `pageInfo`. IDs are strings; `expiresAt` is Unix seconds as a GraphQL Float. Status is pending, expired, accepted, or revoked; expired is derived from pending expiry. Only unexpired pending invitations are listed, in deterministic identity order. Lists contain no token or acceptance URL.

`invitationCreate(input: InvitationCreateInput!)` and `invitationRevoke(id: ID!)` require `member.invite` in the verified organization. Creation trims and ASCII-lowercases email using shared Rust validation. Send returns `InvitationIssuedPayload` with `node { invitation { id email status expiresAt } url emailAdmitted }`; revoke returns `InvitationPayload`. Sending rejects active members and atomically replaces pending invitations for the same normalized recipient. Both new invitations and Portal’s Resend action use invitationCreate; there is no separate resend operation. Repeated or concurrent sends leave one pending identity, with seven days of validity, and invalidate previous links. Expired pending rows remain eligible. Mail admission failure returns false while retaining the invitation and fresh URL. Never automatically retry an uncertain write.

`GET /api/invitations/open?token=…` exchanges a valid invitation link for a dedicated HttpOnly cookie and redirects to `/invitation`, clearing this browser's access/refresh/OTP state. It does not authenticate the recipient or consume the invitation. Exchange responses suppress query values from application request logs and use `no-store` plus `Referrer-Policy: no-referrer`. Configure upstream access logs to omit token query values too.

Cookie-backed `invitationContext` returns `InvitationContextPayload` with organizationName, organizationId, email, expiresAt, and signup. It requires a trusted Origin and independently verified invitation cookie. `emailSignupRequest` and `emailSigninRequest` consume that cookie in COOKIE mode only when EmailInput.invitation is explicitly true (default false). Ordinary requests clear stale invitation cookies. Confirmation selects the invitation flow from the independently verified OTP invitation identity and requires the matching cookie. Requested email must match; OTP claims bind to the invitation identity. Invalid or missing invitation state cannot fall back to ordinary signup after a bound OTP was issued.

Confirmation commits single-use acceptance, membership, and invited-organization session together. New accounts receive default preferences and no personal organization. Existing active memberships retain grants. Success returns ordinary session lifetime metadata and clears invitation/OTP cookies without dropping unrelated Set-Cookie headers.

Business failures use `INVITATION_CONFLICT`/409 or `INVITATION_UNAVAILABLE`/410. Invalid/expired token envelopes retain authentication errors; wrong codes use `INCORRECT_CODE`/401, disabled accounts/organizations and permission denial use `FORBIDDEN`/403, and persistence failures use `SERVICE_UNAVAILABLE`/503. No error echoes credentials. The one-root-mutation transport limit applies.

## Member directory filters and ordering

Member reads default to 20 rows and are capped at 100. The directory’s read-only
integration uses confirmed role/group metadata; assignment and invitation actions
require their separate management operations.

`members` accepts `filter: { roleId: { eq: "<role-id>" } }` to match a direct or group-inherited role in the verified organization. Role filtering requires `member.read`, `role.read`, and `group.read`. It composes with name/email predicates before pagination and retains RLS. Cursors bind to actor, organization, role, filters, and ordering; a cursor from another role selection is rejected.

`currentUserFirst: true` orders the verified caller before the requested `orderBy` and deterministic identity tie-breaker. It is opt-in and defaults to false. The caller must still match every filter; the flag does not insert an extra row or bypass visibility. Ranking is computed in PostgreSQL before pagination, and subsequent pages do not repeat the caller. Cursor identity includes the ranking mode and verified user ID. Portal enables this option and marks its own row with “This is you.”

`Member.role { id name description color owner }` exposes the required direct role separately from inherited roles. It requires member.read and role.read. `Member.groups { id name description }` exposes every joined group and requires member.read and group.read. Both relationships reuse ordinary Role/Group outputs and are loaded in page-wide batches under RLS. Group policy and membership fields retain their own authorization checks. `effectiveRoleIds` and `groupIds` remain available for authorization consumers. Portal displays a required single direct role and a separate Groups column; group-derived roles do not increase the direct-role selection count.

`invitationCreateMany(input: InvitationBatchCreateInput!)` accepts `invitations: [{email}]` with 1–100 recipients. It returns `InvitationIssuedConnection` with complete edges exposing invitation metadata, fresh URL, and emailAdmitted per recipient. All database rows commit together; any recipient conflict rejects the batch. Mailing follows commit and can report admission failure independently per recipient. Lists only return unexpired pending invitations. `Member.joinedAt` is UTC Unix seconds extracted from the member/user distributed ID through Hero; it does not introduce a stored timestamp.

## Member role mutations

`roleAssign(id: ID!, memberId: ID!): RolePayload!` replaces the member’s required direct role. Select node { id name description color owner } to reconcile the saved selection. Role unassignment is not exposed; replacement updates the required `organization_members.role_id` column. IDs remain organization-scoped strings, and group memberships and inherited grants are preserved.

Core requires member.read and role.read, member.role.assign with context.role plus role.assign for the new role, and member.role.unassign with context.role plus role.unassign for the previous role. Owner changes require an active direct Owner. Removing the last active Owner returns LAST_OWNER/409; other ownership permission failures return FORBIDDEN/403. Foreign or missing endpoints return NOT_FOUND/404; concurrent assignment changes return CONFLICT/409. Invalid IDs use BAD_USER_INPUT/400. Changes invalidate affected organization sessions in the same transaction; no-ops do not. The operation requires ordinary user access and retain cookie Origin checks and the one-root-mutation limit. Never automatically replay an uncertain write. See [direct role changes](https://github.com/Midwess/compallm/wiki/Organization-members#direct-role-changes).

## Owner visibility

role(id, includeUnseen: Boolean! = false) and roles(includeUnseen: Boolean! = false) retain role.read and organization scope. Active direct Owners see all roles. Other callers see the marked Owner role only with includeUnseen true. The collection remains complete for that visibility mode. The flag grants no assignment or policy-read permission.

Me.organizationOwner returns whether the verified actor is an active direct Owner. Organization.ownerMemberIds returns the complete active direct Owner identities for the verified active organization, requiring member.read. Portal composes these ordinary resource fields with directory and catalog reads. Group-derived Owner grants do not count toward ownership. All ownership writes serialize on the marked Owner role and persist assignment changes and affected-session invalidation atomically.

The Member output exposes one non-null role, protected by member.read and role.read. The input to groupCreate and groupUpdate cannot assign Owner, regardless of the actor’s ownership. Group construction and replacement enforce this before persistence, and PostgreSQL rejects bypasses. Group role collections remain multi-valued; member role assignment is scalar.

roleAssign rejects replacing the verified actor’s own direct role with SELF_ROLE_CHANGE/403, regardless of Owner status or Cedar grants. The entity requires an actor identity and Core supplies verified user identity before persistence. Re-selecting the current role is an authorized no-op. Other-member writes retain their normal permissions, last-owner checks and atomic session invalidation.

## Onboarding and analytic user profiles

All operations are flat roots using shared Payload outputs, verified user access, existing cookie Origin protection, and the one-root-mutation limit.

| Operation | Contract |
| --- | --- |
| `onboardingContext` | Nullable own membership context: required, flow, step, snapshot settings, and shouldPresent for this sign-in session. Read-only. |
| `onboardingPresent(manual: Boolean! = false)` | Record presentation for the current session; manual opening may initialize a legacy member's welcome flow. |
| `onboardingAdvance(back: Boolean! = false)` | Persist the preceding/next allowed step; validate required profile fields when leaving profile. |
| `onboardingComplete` | Validate the final step and saved profile, clear the member requirement atomically, and return context. Idempotent. |
| `organizationOnboardingSettings` | Current organization's management settings; requires organization.onboarding.read. |
| `organizationOnboardingSettingsUpdate(input)` | Save the settings document; requires organization.onboarding.update. Returns confirmed settings. |
| `analyticUserProfile(key: String!)` | Nullable own key/value record. |
| `analyticUserProfilePut(input)` | Upsert an own key/value record and return the saved value. |

Organization settings contain welcome (up to 4096 characters), up to 20 ordered links (label 1–128 characters, HTTP(S) URL up to 2048), destination, nullable six-digit artwork color, requireFullName, and requireAvatar. Changes affect newly initialized onboarding only. `ONBOARDING_REQUIREMENTS`/422 means required persisted profile fields are missing; `ONBOARDING_CONFLICT`/409 requires reloading progress.

AnalyticsService accepts opaque, case-sensitive keys of 1–64 Unicode characters and values of 0–256 characters. `analytic_users_profile` uses `(user_id, key)` as its primary key and replaces the current value without history or generic timestamps. Identity comes from the verified credential. Self-only RLS protects reads and writes. Future analytic tables use the `analytic_` prefix. Listing, deletion, and administrative reporting are not exposed. Analytics cannot change eligibility, requirements, completion, or authorization.

## Passkey integration

[Passkeys](https://github.com/Midwess/compallm/wiki/Login-passkeys) defines the optional security step after signup and invitation OTP verification, discoverable passkey signin, credential management, dedicated reauthentication, GraphQL contracts and RP configuration. The implementation requires its migrations before deployment; existing email login remains available.
