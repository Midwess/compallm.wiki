# Application API

[Home](https://github.com/Midwess/compallm/wiki/Home) → Application API

## Contract and implementation

The application API uses a Rust-owned GraphQL schema with Juniper and its Axum integration. Core owns business rules and Cedar authorization; PostgreSQL owns SeaORM queries and persistence. Follow the [GraphQL guidelines](https://github.com/Midwess/compallm/wiki/GraphQL-guidelines).

Implementation: Rust input/output types and the authenticated `POST /api/graphql` session query are implemented. The previous REST endpoints, controllers/middleware, generated network clients, and generation toolchain are removed. Public authentication and management operations remain pending. Core authentication, session/token behavior, domain validation, persistence, and offline component previews remain. Portal authentication operations and session restoration report unavailable transport; they cannot simulate successful authentication.

## Rust-owned schema and one generation command

Define GraphQL objects, inputs, queries, mutations, and resolvers under `api/src/graphql`. The schema file is generated from Rust; it is never maintained independently. Frontend operation documents select the fields each consumer needs rather than redefining the schema.

The type foundation uses Juniper 0.18 and juniper_axum 0.4 with optional default features disabled and keeps GraphQL dependencies in the API crate. Mutation inputs are separate Rust `GraphQLInputObject` structs deriving Validify. Shared email-code request/confirmation shapes reuse `EmailInput` and `EmailCodeInput`; cookie delivery is the default and token delivery must be explicit. Call `validify()` after GraphQL coercion and before invoking Core: deriving the trait does not execute it. Use the existing Rust email parser and normalization; confirmation trims the six-ASCII-digit code. Never trace submitted input values or derive Debug on credential inputs; Juniper input fields do not provide the previous secret annotation.

Output objects are thin newtypes around Core User, Organization, Session, Provider, and ProviderModel entities, with `From` conversions and explicit field resolvers. IDs serialize as strings. Public identity projections expose only identity/display fields; provider projections initially contain safe metadata rather than connections, headers, credentials, or costs. Session output contains scoped identity, not token material or permission source. These objects do not prove authorization: future operation resolvers must establish actual resource scope and permissions before returning them.

The initial HTTP integration mounts `POST /api/graphql` with the authenticated `session` query, private verified request context, primary session freshness, cookie renewal, and explicit Bearer rejection semantics. See [GraphQL HTTP transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport) for the initial scope, delivery rules, limits, and verification contract. Management mutations, public authentication/refresh operations, and TypeScript validation export remain separate work.

The planned `cargo run -p compallm-api -- generate` command exports the schema and Rust-owned validation metadata, invokes GraphQL Code Generator with its client preset, and builds the shared contract package. Generated outputs include TypeScript schema/input types, operation variables/results, fragments, executable documents, and preserved descriptions. Custom scalars retain exact string representations where necessary.

Generation runs without starting the server, contacting the database, executing migrations, or publishing documentation. The command and frontend generation configuration are not implemented in the cleanup stage; startup and builds do not invoke a missing generator. Runtime Zod schemas and UI types still used by offline forms remain interim snapshots until the replacement exporter is implemented. The network-client export is removed. No new independent frontend validation rules are introduced.

## HTTP composition

The application hook `before_routes` registers `POST /api/graphql` explicitly, attaches the shared Axum authentication middleware and JSON body limit, and supplies the schema as handler state. DI retains the shared schema and authentication dependencies separately. Configuration remains under the existing `settings.graphql` keys.

`api/src/graphql` owns schema construction, domain operations, and input/output definitions. The small Axum adapter lives in `api/src/handlers/graphql.rs`: extract `State<ApplicationSchema>`, shared services, and `Extension<VerifiedAccess>`, construct typed GraphqlContext, execute, and adapt HTTP errors/responses. No GraphQL-owned router or Transport wrapper is needed. This composition is implemented; operation behavior and authentication contracts are preserved.

## Resolver dependencies

DI constructs Core services once and retains an `Arc<Services>` separately from the shared `Arc<RootNode<...>>` schema. Axum supplies services through an extension and the schema through handler state. The request adapter combines the service handle and middleware-produced VerifiedAccess in `GraphqlContext`, which implements `juniper::Context`. Resolvers declare this context type and receive `&GraphqlContext` directly; they do not call global DI, construct services, or look up dependencies by type.

Caller identity is request-only. Never store it in the schema, shared service container, or root objects. The handler passes `&context` to Juniper request execution; concurrent requests use independent contexts. Clients submit credentials, never trusted context values.

For resolver dependency access:

```rust
fn session(context: &GraphqlContext) -> Session {
    context.access().access().session.clone().into()
}
// A business operation uses context.services() and the verified caller.
```

Keep operation implementations in their domain modules. One explicit `#[graphql_object(context = GraphqlContext)]` Query root delegates to domain functions, including auth's session projection. Add a Mutation root only when an implemented mutation exists; use EmptyMutation/EmptySubscription for absent capabilities. Inputs derive GraphQLInputObject and Validify, enums derive GraphQLEnum, and output wrappers use graphql_object. Call Validify explicitly before Core; Core owns business invariants/resource authorization and PostgreSQL owns SeaORM access. Queries and nested fields perform no business writes. Request-local loaders remain scoped by caller and organization.

The Juniper migration is planned. Verification preserves mock-backed authentication and renewal behavior and concurrent identity isolation, with compilation/Clippy/format checks. Public login, management operations, and generation remain pending. Juniper is selected for current maintainer activity and explicit typed context; repository popularity is not a correctness or performance guarantee.

## Authorization and delivery

Shared Axum route middleware supplies verified user access claims and organization scope through request extensions; the GraphQL adapter constructs a typed request context. The shared middleware is implemented and contains no GraphQL dependency. Public email-code requests, OTP confirmations, access requests, and explicit refresh have distinct credential requirements. Core services remain authoritative on direct and nested entry points; schema guards cannot replace them.

Preserve the signed permission snapshot, authoritative session-version lookup, automatic cookie renewal, explicit Bearer refresh, Origin protection, and secret-free cookie-mode responses. Keep writes and affected-session invalidation atomic. Resolve combined authority-changing mutations, safe retry behavior, error mapping, scalar coercion, input normalization/export, pagination adapters, and execution budgets before exposing operations.

See [session contracts](https://github.com/Midwess/compallm/wiki/Authorization-sessions), [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation), and [provider configuration](https://github.com/Midwess/compallm/wiki/Provider-contract).
