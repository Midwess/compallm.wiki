# Application API

[Home](https://github.com/Midwess/compallm/wiki/Home) → Application API

## Contract and implementation

The application API uses a Rust-owned GraphQL schema with `async-graphql` and its Axum integration. Core owns business rules and Cedar authorization; PostgreSQL owns SeaORM queries and persistence. Follow the [GraphQL guidelines](https://github.com/Midwess/compallm/wiki/GraphQL-guidelines).

Implementation: Rust input/output types and the authenticated `POST /api/graphql` session query are implemented. The previous REST endpoints, controllers/middleware, generated network clients, and generation toolchain are removed. Public authentication and management operations remain pending. Core authentication, session/token behavior, domain validation, persistence, and offline component previews remain. Portal authentication operations and session restoration report unavailable transport; they cannot simulate successful authentication.

## Rust-owned schema and one generation command

Define GraphQL objects, inputs, queries, mutations, and resolvers under `api/src/graphql`. The schema file is generated from Rust; it is never maintained independently. Frontend operation documents select the fields each consumer needs rather than redefining the schema.

The type foundation uses async-graphql 7.2.1 with optional default features disabled and keeps GraphQL dependencies in the API crate. Mutation inputs are separate Rust `InputObject` structs deriving Validify. Shared email-code request/confirmation shapes reuse `EmailInput` and `EmailCodeInput`; cookie delivery is the default and token delivery must be explicit. Call `validify()` after GraphQL coercion and before invoking Core: deriving the trait does not execute it. Use the existing Rust email parser and normalization; confirmation trims the six-ASCII-digit code. Mark credential-related input fields secret for tracing, and avoid debug representations containing submitted values.

Output objects are thin newtypes around Core User, Organization, Session, Provider, and ProviderModel entities, with `From` conversions and explicit field resolvers. IDs serialize as strings. Public identity projections expose only identity/display fields; provider projections initially contain safe metadata rather than connections, headers, credentials, or costs. Session output contains scoped identity, not token material or permission source. These objects do not prove authorization: future operation resolvers must establish actual resource scope and permissions before returning them.

The initial HTTP integration mounts `POST /api/graphql` with the authenticated `session` query, private verified request context, primary session freshness, cookie renewal, and explicit Bearer rejection semantics. See [GraphQL HTTP transport](https://github.com/Midwess/compallm/wiki/GraphQL-transport) for the initial scope, delivery rules, limits, and verification contract. Management mutations, public authentication/refresh operations, and TypeScript validation export remain separate work.

The planned `cargo run -p compallm-api -- generate` command exports the schema and Rust-owned validation metadata, invokes GraphQL Code Generator with its client preset, and builds the shared contract package. Generated outputs include TypeScript schema/input types, operation variables/results, fragments, executable documents, and preserved descriptions. Custom scalars retain exact string representations where necessary.

Generation runs without starting the server, contacting the database, executing migrations, or publishing documentation. The command and frontend generation configuration are not implemented in the cleanup stage; startup and builds do not invoke a missing generator. Runtime Zod schemas and UI types still used by offline forms remain interim snapshots until the replacement exporter is implemented. The network-client export is removed. No new independent frontend validation rules are introduced.

## HTTP composition

The application hook `before_routes` registers `POST /api/graphql` explicitly, attaches the shared Axum authentication middleware and JSON body limit, and supplies the schema as handler state. DI retains the shared schema and authentication dependencies separately. Configuration remains under the existing `settings.graphql` keys.

`api/src/graphql` owns schema construction, domain operations, and input/output definitions. The small Axum adapter lives in `api/src/handlers/graphql.rs`: extract `State<ApplicationSchema>` and `Extension<VerifiedAccess>`, attach caller claims to request data, execute, and adapt HTTP errors/responses. No GraphQL-owned router or Transport wrapper is needed. This composition refactor is planned; operation behavior and authentication contracts are preserved.

## Resolver dependencies

DI constructs Core services once and passes a typed `Services` container to the schema builder. Register that container with `Schema::build(...).data(services)`. The initial container holds the existing AuthService reference; add concrete services when their operations require them. Resolver code reads `ctx.data::<Services>()?` rather than calling global DI or constructing services. The API library does not depend on the binary's DI container.

Verified caller claims belong only to request data: middleware inserts `VerifiedAccess` into Axum extensions, the HTTP handler extracts it, and `schema.execute(request.data(access))` makes it available through `ctx.data::<VerifiedAccess>()`. Never register caller identity in shared schema data or root-object state. Schema data shares dependencies, not caller authority; concurrent requests retain independent identities.

For resolver dependency access:

```rust
let services = ctx.data::<Services>()?;
let access = ctx.data::<VerifiedAccess>()?;
// Pass access.access() to the Core operation requiring caller authority.
```

Keep operation implementations in their domain modules. The auth query module owns `session`; the schema module composes domain query objects with `MergedObject` into one flat Query root. Add a Mutation root only when an implemented mutation exists. Resolvers normalize inputs with Validify when applicable, call Core with verified access, and convert outputs/errors. Core owns business invariants and resource authorization; PostgreSQL owns SeaORM access. Queries and nested fields perform no business writes. Scope and invalidate request-local loaders before adding them to relationship reads.

The service-injection and domain-query wiring is implemented. Mock-backed authentication requests verify the middleware bridge and concurrent sessions through one shared schema. Public login, management operations, and generation remain pending.

## Authorization and delivery

Shared Axum route middleware supplies verified user access claims and organization scope through request extensions; the GraphQL adapter copies them into schema context. The shared middleware is implemented and contains no GraphQL dependency. Public email-code requests, OTP confirmations, access requests, and explicit refresh have distinct credential requirements. Core services remain authoritative on direct and nested entry points; schema guards cannot replace them.

Preserve the signed permission snapshot, authoritative session-version lookup, automatic cookie renewal, explicit Bearer refresh, Origin protection, and secret-free cookie-mode responses. Keep writes and affected-session invalidation atomic. Resolve combined authority-changing mutations, safe retry behavior, error mapping, scalar coercion, input normalization/export, pagination adapters, and execution budgets before exposing operations.

See [session contracts](https://github.com/Midwess/compallm/wiki/Authorization-sessions), [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation), and [provider configuration](https://github.com/Midwess/compallm/wiki/Provider-contract).
