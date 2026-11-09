# Application API

[Home](https://github.com/Midwess/compallm/wiki/Home) → Application API

## Contract and implementation

The application API uses a Rust-owned GraphQL schema with Juniper and its Axum integration. Core owns business rules and Cedar authorization; PostgreSQL owns SeaORM queries and persistence. Follow the [GraphQL guidelines](https://github.com/Midwess/compallm/wiki/GraphQL-guidelines).

Implementation: Rust input/output types and the authenticated `POST /api/graphql` session query are implemented. The previous REST endpoints, controllers/middleware, generated network clients, and generation toolchain are removed. Public authentication and management operations remain pending. Core authentication, session/token behavior, domain validation, persistence, and offline component previews remain. Portal authentication operations and session restoration report unavailable transport; they cannot simulate successful authentication.

## Rust-owned schema and one generation command

Define GraphQL objects, inputs, queries, mutations, and resolvers under `api/src/graphql`. The schema file is generated from Rust; it is never maintained independently. Frontend operation documents select the fields each consumer needs rather than redefining the schema.

The type foundation uses Juniper 0.18 and juniper_axum 0.4 with optional default features disabled and keeps GraphQL dependencies in the API crate. Mutation inputs are separate Rust `GraphQLInputObject` structs deriving Validify. Shared email-code request/confirmation shapes reuse `EmailInput` and `EmailCodeInput`; cookie delivery is the default and token delivery must be explicit. Call `validify()` after GraphQL coercion and before invoking Core: deriving the trait does not execute it. Use the existing Rust email parser and normalization; confirmation trims the six-ASCII-digit code. Never trace submitted input values or derive Debug on credential inputs.

Output objects are thin newtypes around Core User, Organization, Session, Provider, and ProviderModel entities, with `From` conversions and explicit field resolvers. IDs serialize as strings. Public identity projections expose only identity/display fields; provider projections initially contain safe metadata rather than connections, headers, credentials, or costs. Session output contains scoped identity, not token material or permission source. These objects do not prove authorization: future operation resolvers must establish actual resource scope and permissions before returning them.

The initial HTTP integration mounts `POST /api/graphql` with the authenticated `session` query, private verified request context, primary session freshness, cookie renewal, and explicit Bearer rejection semantics. See [GraphQL HTTP transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport) for the initial scope, delivery rules, limits, and verification contract. Management mutations, public authentication/refresh operations, remain separate work.

The single `cargo run -p compallm-api -- generate` entry point is implemented. It exports Juniper SDL and Rust-owned validation JSON Schema, runs GraphQL Code Generator's client preset for authored operation documents, emits shared Zod schemas/types/entry guards, and builds `@compallm/contract`. Validify inputs use a focused ExportValidation derive backed by Schemars; custom validators have explicit metadata and browser mappings. Only actual GraphQL inputs are registered for validation export. Provider previews retain explicitly labeled TypeScript snapshots until provider GraphQL inputs are defined; remove the parallel api/src/contract DTO tree.

See [shared validation](https://github.com/Midwess/compallm/wiki/Portal-validation) for generation ownership, supported-rule handling and verification. The command never starts the app, accesses the database, runs migrations, or publishes Wiki pages. Existing safe response/catalog display snapshots remain until their operations are defined. Generated artifacts are checked in and verified by CI; runtime input and operation definitions remain Rust-owned.

## HTTP composition

The application hook `before_routes` registers `POST /api/graphql` explicitly, attaches the shared Axum authentication middleware and JSON body limit, and supplies the schema as handler state. DI retains the shared schema and authentication dependencies separately. Configuration remains under the existing `settings.graphql` keys.

`api/src/graphql` owns schema construction, domain operations, and input/output definitions. The small Axum adapter lives in `api/src/handlers/graphql.rs`: extract `State<ApplicationSchema>`, the shared DI reference, and `Extension<VerifiedAccess>`, construct typed GraphqlContext, execute, and adapt HTTP errors/responses. No GraphQL-owned router or Transport wrapper is needed. This composition is implemented; operation behavior and authentication contracts are preserved.

## Resolver dependencies

DI owns and constructs the shared Core services once. Expose the existing `Di` and its mailing-worker dependency from the API library so HTTP delivery and GraphQL can reference that same container. Axum supplies `&Di` as an extension and the schema as handler state. Remove the separate Services container. The request adapter constructs GraphqlContext from the permanent DI reference and middleware-produced VerifiedAccess; caller identity is never stored in DI or the schema.

Resolvers request individual dependencies through Juniper's native `#[graphql(context)]` parameter attribute. Implement `FromContext<Di> for AuthService` to borrow the initialized service, and `FromContext<GraphqlContext> for AuthService` to delegate to DI. Implement the equivalent request projection for VerifiedAccess. Resolvers and domain functions receive only the service/access types they need; they do not receive DI, call global DI, or construct services. The session resolver requests only VerifiedAccess and performs no service lookup or additional freshness read.

```rust
impl FromContext<Di> for AuthService {
    fn from(di: &Di) -> &Self { di.auth_service() }
}

// Inside the root's #[graphql_object(context = GraphqlContext)] implementation:
fn session(#[graphql(context)] access: &VerifiedAccess) -> Session {
    access.access().session.clone().into()
}
```

FromContext is an infallible synchronous borrow, not a resource factory or authentication guard. Dependencies retain their owner's lifetime: shared services use the existing permanent DI lifecycle; request-local values stay in the request context; operation-local resources stay in the business operation. Projection does not require extra copies or a separate dependency registry. The endpoint still requires verified user access; public/OTP/refresh credential policies remain separate work. Concurrent requests keep independent identity.

Keep operation implementations in their domain modules. One explicit `#[graphql_object(context = GraphqlContext)]` Query root delegates to domain functions, including auth's session projection. Add a Mutation root only when an implemented mutation exists; use EmptyMutation/EmptySubscription for absent capabilities. Inputs derive GraphQLInputObject and Validify, enums derive GraphQLEnum, and output wrappers use graphql_object. Call Validify explicitly before Core; Core owns business invariants/resource authorization and PostgreSQL owns SeaORM access. Queries and nested fields perform no business writes. Request-local loaders remain scoped by caller and organization.

The Juniper foundation and DI service projections are implemented. Verification covers mock-backed authentication and renewal behavior and concurrent identity isolation, with compilation/Clippy/format checks. Public login, management operations, and frontend network integration remain pending. Juniper is selected for current maintainer activity and explicit typed context; repository popularity is not a correctness or performance guarantee.

## Authorization and delivery

Shared Axum route middleware supplies verified user access claims and organization scope through request extensions; the GraphQL adapter constructs a typed request context. The shared middleware is implemented and contains no GraphQL dependency. Public email-code requests, OTP confirmations, access requests, and explicit refresh have distinct credential requirements. Core services remain authoritative on direct and nested entry points; schema guards cannot replace them.

Preserve the signed permission snapshot, authoritative session-version lookup, automatic cookie renewal, explicit Bearer refresh, Origin protection, and secret-free cookie-mode responses. Keep writes and affected-session invalidation atomic. Resolve combined authority-changing mutations, safe retry behavior, error mapping, scalar coercion, input normalization/export, pagination adapters, and execution budgets before exposing operations.

See [session contracts](https://github.com/Midwess/compallm/wiki/Authorization-sessions), [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation), and [provider configuration](https://github.com/Midwess/compallm/wiki/Provider-contract).
