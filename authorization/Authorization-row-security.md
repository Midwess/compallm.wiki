# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Scope and status

PostgreSQL RLS protects repository reads and writes when an application filter or permission check is omitted. Filters apply before pagination and aggregation. Core service authorization is separate work; RLS cannot authorize external effects.

The migration, PostgreSQL adapter and HTTP membership bridge are implemented. Database checks cover the supported rules and connection lifecycle locally. Production-scale performance remains unmeasured. No new GraphQL business operations are exposed.

Protection covers organization boundaries, resource IDs, enabled-model conditions, Owner-role exclusions and organization-scoped relationships. Handwritten migrations own table policies, privileges and column guards. Customer role changes update permission records and invalidate sessions; they require no customer-specific RLS DDL.

## Request authority

Application startup initializes the default connection once. `DbContext::default()` and fresh contexts share the pool without sharing request authority. `DbContext::current()` requires an active scope. Services resolve that scope when needed and retain no DbContext in constructors. Background and spawned tasks must enter an explicit scope.

`context.scope(operation)` activates that context for the operation and restores
the previous context on completion, failure, panic, or cancellation. It accepts a Result-returning future and returns that result, including context-entry failures through the operation’s error type. Outside a transaction, scopes may switch authority explicitly. Inside a transaction, same-authority scopes retain its connection; a scope cannot escape it or change authority.
For an async function whose whole body uses one scope, import `compallm_core::persistent::db_context` and prefer `#[db_context::root]` or `#[db_context::current]`. The attributes select root/current authority and provide an implicit local `db` binding to the body, restoring the caller’s scope on completion or cancellation. Use `db` directly for transactions instead of calling DbContext::current(); reserve that name for the attribute. Functions return Result with an error convertible from ConnectionError; borrowed inputs, early returns and `?` remain valid. The attributes add no transaction or permission decision. `current` retains an active transaction; `root` selects unrestricted authority and reuses an active root transaction. Entering root from a restricted transaction is rejected. Ordinary repository functions inherit their scope without an attribute.

`context.transaction(operation)` starts a transaction using that context's
connection and authority, activates its transaction context for the operation,
and restores the previous scope afterward. A transaction context joins its own
transaction, so nested work uses `DbContext::current()?.transaction(...)` to
participate without a new BEGIN or savepoint. Passing another same-authority context retains the active transaction. Cross-authority attempts fail before the operation runs and mark the active transaction for rollback, even when the caller catches the error. Distinct restricted authority loaders are treated as different authority. No surrounding `scope()` call is needed for a transaction;
ordinary scope entry does not create one. `request_scope()` remains the single-use HTTP request entry point
and rejects an already active scope.

Authentication middleware creates a fresh handler context and a separate trusted authentication context for every request. Authorization middleware configures the existing lazy member restriction once before handler database work. Profile, preference and organization handlers use that current context without creating fresh scopes or reapplying restrictions. User and organization IDs coexist in the same settings; each table policy consumes the fields it needs. The loader uses the same `AuthorizationContext` supplied through request extensions. The first protected query verifies credentials and primary session freshness, prepares MemberPermission, and binds its user, organization and Cedar settings. Public operations and anonymous introspection need not load membership.

`AuthorizationContext::member_permission()` returns a shared `Arc<MemberPermission>`. DbContext clones, nested transactions and concurrent callers reuse the same permission, converted settings and failures. Cancelling one waiter preserves the loader future. A context and its clones cannot be reused for another request. Restrictions cannot be replaced after registration, a query or transaction begins.

Authentication must not query through the restriction it is loading. `AuthenticationContext::execute(...)` runs Core authentication operations in its explicit trusted scope. Token selection, freshness and renewal use that scope internally. Authentication mutations use it for login, refresh and revocation. Completion restores the handler's restricted scope. Core AuthService entry points use the root attribute without service-level context checks. DbContext alone handles nested transactions and permission-mode compatibility. Signup starts or joins its root transaction. RBAC write phases use the root attribute on private write functions after caller-scoped prerequisites and authorization; transaction blocks still contain both persistence changes and session invalidation. Services do not duplicate transaction-mode guards such as ensure_write_context. Permission invalidation participates in its caller’s root transaction so authority changes and session versions commit together. Ordinary business queries cannot acquire trusted access from missing credentials. Middleware never examines GraphQL documents or resolver names.

## Repository scope

Member listing and identity lookup, role metadata listing, and group metadata listing and lookup obtain their organization authority from the current DbContext. They accept target IDs, filters, pagination and ordering as needed, without separate actor or organization parameters. Repositories assume the caller has established authority and perform no additional permission checks. Missing authority on a restricted connection exposes no organization rows through RLS. The authorized caller supplies member cursor-binding metadata derived from verified actor and organization identity; repositories do not inspect RLS settings. RLS supplies mandatory organization predicates before pagination.

Explicit organization IDs remain on compound lookups and writes used by trusted authentication, public organization profiles and root RBAC transactions. Those IDs identify an operation's target when RLS is intentionally unavailable; removing them would lose the scope needed for trusted execution. User-profile lookups also retain target user IDs because authenticated users can read other users.

## Prepared settings

DbContext holds one connection handle and its existing lazy membership loader. `PostgresConnection` holds the shared pool, optional transaction state and a once-initialized optional `Rls`. Core contains no PostgreSQL or SeaORM types.

`Rls` is a lazy handle. Its first `get().await` prepares immutable `RlsSettings` and serializes settings once. Direct and group-inherited principal membership is resolved during preparation. Every defined action has separate permit and forbid conditions plus a mandatory organization boundary. No matching permit denies access; a matching forbid overrides permits.

Supported conditions include entity identity/type/ancestry, organization and related-entity equality, enabled attributes and AND/OR/NOT. Specific-resource grants can restrict edits to model 17 in organization 42. Unsupported expressions fail the complete conversion. Role policy publication must enforce this subset before management operations are exposed.

Settings contain `app.user_id`, `app.organization_id`, `app.rls_version = 1` and `app.<action name>` JSON permit/forbid data. Organization authority supplies the same verified user identity as personal authority. Both user and organization identities are bound once; table policies select which settings to consume. PostgreSQL does not execute these values as SQL. Installed helpers bind resource and context fields to actual records and reject missing, malformed or unknown-version authority. PostgreSQL trusts the backend to supply these values; frontend claims cannot set them.

## Database enforcement

The migration installs a non-inherited `compallm_restricted` role, private helpers and policies on eleven tables. Organization restrictions and operation restrictions remain restrictive policies even alongside permissive grants. UPDATE checks existing and resulting rows. Column triggers separate configuration, pricing and credential changes and prevent identity or ownership changes. Relationship edits use INSERT/DELETE; route updates preserve their endpoints.

Role policy source is excluded from direct SELECT privileges and accessed through a permission-checked helper. Model usability has a separate helper so ordinary discovery can include disabled models. Provider read includes credentials and secret-header values. SELECT permissions may also constrain UPDATE, DELETE and RETURNING. [PostgreSQL policy composition](https://www.postgresql.org/docs/current/sql-createpolicy.html)

Runtime protected operations explicitly switch to the restricted role. Superusers and BYPASSRLS roles bypass policies; table owners normally do too. Deployment and trusted authentication access must remain separate from exposed query execution. SECURITY DEFINER helpers have fixed search paths, bounded metadata results and independent scope checks.

## Personal data policies

Authenticated users can read all columns of all user rows at the database layer. Profile lookups require verified user access; absent or disabled users return null. Existing GraphQL fields retain their domain shape, and email is readable across user identities. Database visibility does not add new GraphQL fields.

Only the current user can update their profile row. Column privileges allow updates to display name, username and avatar path; identity, email, account status and authentication metadata remain system-managed. Users cannot insert or delete user rows through ordinary restricted contexts. Signup and authentication retain their explicit trusted scopes.

Preferences have separate SELECT, INSERT and UPDATE policies requiring `user_id = (SELECT compallm_rls.user_id())`. UPDATE checks both the existing and resulting row. Only preference JSONB columns are writable; user identity is immutable and DELETE is unavailable. Reset updates stored values rather than deleting the record. Missing or invalid identity denies personal data access. The user-ID helper checks the RLS version, returns BIGINT, and has a fixed search path.

Policies compare bare indexed columns with statement-level identity subqueries. Existing primary keys on users.id and user_preferences.user_id support ownership lookups and updates without additional indexes. Restricted-role query plans must be inspected; RLS is not a guarantee of faster execution. Session, API-key and usage access rules remain separate decisions.

## Connection lifecycle

Resolve the required user or member authority before borrowing a physical connection. Ordinary queries acquire a private `ActiveConnection` guard, save the prior role, mark the connection dirty, apply the restricted role and bind settings in one parameterized batch. SeaORM executes on that same connection. Trusted queries use the guard without policy setup.

Successful execution explicitly awaits clearing the applied settings and restoring the prior role. Only then can the connection return to the pool. `Drop` cannot await cleanup: a dirty guard calls SQLx `close_on_drop`. Failed setup, query errors, cleanup errors, cancellation and unwinding therefore discard the connection. Explicit transactions bind transaction-local settings once. Commit or rollback restores the settings.

Independent queries borrow independently; excess work waits for the pool. No physical connection is reserved for an entire request or held across unrelated external calls. A physical connection executes sequentially. Separate SET and SELECT calls through a pooled DatabaseConnection cannot establish a shared execution scope. [SeaORM pooling](https://www.sea-ql.org/SeaORM/docs/install-and-config/connection/)

## Performance and verification

[PostGraphile](https://postgraphile.org/postgraphile/5/security/) uses trusted settings and database policies; its default [pgSettings adapter](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) scopes settings through transactions. Compallm's ordinary queries use explicit cleanup.

Keep organization/resource/relationship predicates indexed and planner-visible. Organization-wide read decisions use row-independent scalar subqueries. Resource-dependent writes interpret prepared conditions for candidate rows; relationship checks use indexed lookups. These still incur per-row work. Avoid repeated authority loading and per-row Cedar execution. [Function guidance](https://postgraphile.org/postgraphile/5/functions/)

Measure EXPLAIN (ANALYZE, BUFFERS), counts, pagination, nested reads, settings roundtrips and pool waits against equivalent explicit filters. [Graphile best practices](https://postgraphile.org/postgraphile/5/best-practices/) and [production experience](https://www.postgraphile.org/news/2026-10-28-v5.2-published/) inform plan inspection; RLS does not guarantee faster queries.

Verify missing/denied authority, foreign rows, forbids, assignments, column boundaries, session invalidation, concurrency and cancellation. Mock-backed tests cover existing GraphQL authentication flows. The opt-in HTTP/PostgreSQL check requires `COMPALLM_TEST_DATABASE_URL` with the migration already applied; it never migrates or starts the application.
