# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Scope and status

PostgreSQL RLS protects repository reads and writes when an application filter or permission check is omitted. Filters apply before pagination and aggregation. Core service authorization is separate work; RLS cannot authorize external effects.

The migration, PostgreSQL adapter and HTTP membership bridge are implemented. Database checks cover the supported rules and connection lifecycle locally. Production-scale performance remains unmeasured. No new GraphQL business operations are exposed.

Protection covers organization boundaries, resource IDs, enabled-model conditions, Owner-role exclusions and organization-scoped relationships. Handwritten migrations own table policies, privileges and column guards. Customer role changes update permission records and invalidate sessions; they require no customer-specific RLS DDL.

## Request authority

Application startup initializes the default connection once. `DbContext::default()` and fresh contexts share the pool without sharing request authority. `DbContext::current()` requires an active scope. Services resolve that scope when needed and retain no DbContext in constructors. Background and spawned tasks must enter an explicit scope.

`context.scope(operation)` activates that context for the operation and restores
the previous context on completion, failure, panic, or cancellation. It returns
the operation's output directly and accepts both unrestricted and restricted
contexts. Explicitly scoping a different context also switches away from an
active transaction for that operation. To keep using a transaction, scope the
context returned by `DbContext::current()` inside it.
`context.transaction(operation)` starts a transaction using that context's
connection and authority, activates its transaction context for the operation,
and restores the previous scope afterward. A transaction context joins its own
transaction, so nested work uses `DbContext::current()?.transaction(...)` to
participate without a new BEGIN or savepoint. Passing another context explicitly
starts independent work. No surrounding `scope()` call is needed for a transaction;
ordinary scope entry does not create one. `request_scope()` remains the single-use HTTP request entry point
and rejects an already active scope.

Authentication middleware creates a fresh handler context and a separate trusted authentication context for every request. Authorization middleware attaches `.restrict(loader)` before handler database work. The loader uses the same `AuthorizationContext` supplied through request extensions. The first protected query verifies credentials and primary session freshness, prepares organization-bound `MemberPermission`, then prepares RLS settings. Public operations and anonymous introspection need not load membership.

`AuthorizationContext::member_permission()` returns a shared `Arc<MemberPermission>`. DbContext clones, nested transactions and concurrent callers reuse the same permission, converted settings and failures. Cancelling one waiter preserves the loader future. A context and its clones cannot be reused for another request. Restrictions cannot be replaced after registration, a query or transaction begins.

Authentication must not query through the restriction it is loading. `AuthenticationContext::execute(...)` runs Core authentication operations in its explicit trusted scope. Token selection, freshness and renewal use that scope internally. Authentication mutations use it for login, refresh and revocation. Completion restores the handler's restricted scope. Ordinary business queries cannot acquire trusted access from missing credentials. Middleware never examines GraphQL documents or resolver names.

## Prepared settings

DbContext holds one connection handle and its lazy membership loader. `PostgresConnection` holds the shared pool, optional transaction state and a once-initialized optional `Rls`. Core contains no PostgreSQL or SeaORM types.

`Rls` is a lazy handle. Its first `get().await` prepares immutable `RlsSettings` and serializes settings once. Direct and group-inherited principal membership is resolved during preparation. Every defined action has separate permit and forbid conditions plus a mandatory organization boundary. No matching permit denies access; a matching forbid overrides permits.

Supported conditions include entity identity/type/ancestry, organization and related-entity equality, enabled attributes and AND/OR/NOT. Specific-resource grants can restrict edits to model 17 in organization 42. Unsupported expressions fail the complete conversion. Role policy publication must enforce this subset before management operations are exposed.

Settings contain `app.organization_id`, `app.rls_version = 1` and `app.<action name>` JSON permit/forbid data. PostgreSQL does not execute these values as SQL. Installed helpers bind resource and context fields to actual records and reject missing, malformed or unknown-version authority. PostgreSQL trusts the backend to supply these values; frontend claims cannot set them.

## Database enforcement

The migration installs a non-inherited `compallm_restricted` role, private helpers and policies on eleven tables. Organization restrictions and operation restrictions remain restrictive policies even alongside permissive grants. UPDATE checks existing and resulting rows. Column triggers separate configuration, pricing and credential changes and prevent identity or ownership changes. Relationship edits use INSERT/DELETE; route updates preserve their endpoints.

Role policy source is excluded from direct SELECT privileges and accessed through a permission-checked helper. Model usability has a separate helper so ordinary discovery can include disabled models. Provider read includes credentials and secret-header values. SELECT permissions may also constrain UPDATE, DELETE and RETURNING. [PostgreSQL policy composition](https://www.postgresql.org/docs/current/sql-createpolicy.html)

Runtime protected operations explicitly switch to the restricted role. Superusers and BYPASSRLS roles bypass policies; table owners normally do too. Deployment and trusted authentication access must remain separate from exposed query execution. SECURITY DEFINER helpers have fixed search paths, bounded metadata results and independent scope checks.

## Connection lifecycle

Resolve membership before borrowing a physical connection. Ordinary queries acquire a private `ActiveConnection` guard, save the prior role, mark the connection dirty, apply the restricted role and bind settings in one parameterized batch. SeaORM executes on that same connection. Trusted queries use the guard without policy setup.

Successful execution explicitly awaits clearing the applied settings and restoring the prior role. Only then can the connection return to the pool. `Drop` cannot await cleanup: a dirty guard calls SQLx `close_on_drop`. Failed setup, query errors, cleanup errors, cancellation and unwinding therefore discard the connection. Explicit transactions bind transaction-local settings once; commit or rollback restores them.

Independent queries borrow independently; excess work waits for the pool. No physical connection is reserved for an entire request or held across unrelated external calls. A physical connection executes sequentially. Separate SET and SELECT calls through a pooled DatabaseConnection cannot establish a shared execution scope. [SeaORM pooling](https://www.sea-ql.org/SeaORM/docs/install-and-config/connection/)

## Performance and verification

[PostGraphile](https://postgraphile.org/postgraphile/5/security/) uses trusted settings and database policies; its default [pgSettings adapter](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) scopes settings through transactions. Compallm's ordinary queries use explicit cleanup.

Keep organization/resource/relationship predicates indexed and planner-visible. Organization-wide read decisions use row-independent scalar subqueries. Resource-dependent writes interpret prepared conditions for candidate rows; relationship checks use indexed lookups. These still incur per-row work. Avoid repeated authority loading and per-row Cedar execution. [Function guidance](https://postgraphile.org/postgraphile/5/functions/)

Measure EXPLAIN (ANALYZE, BUFFERS), counts, pagination, nested reads, settings roundtrips and pool waits against equivalent explicit filters. [Graphile best practices](https://postgraphile.org/postgraphile/5/best-practices/) and [production experience](https://www.postgraphile.org/news/2026-10-28-v5.2-published/) inform plan inspection; RLS does not guarantee faster queries.

Verify missing/denied authority, foreign rows, forbids, assignments, column boundaries, session invalidation, concurrency and cancellation. Mock-backed tests cover existing GraphQL authentication flows. The opt-in HTTP/PostgreSQL check requires `COMPALLM_TEST_DATABASE_URL` with the migration already applied; it never migrates or starts the application.
