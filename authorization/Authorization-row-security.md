# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Problem and decision

Protected GraphQL reads may call repositories directly. Omitting a Cedar check or organization filter can expose data. Filtering fetched rows also complicates pagination, counts and exports.

PostgreSQL Row-Level Security (RLS) will restrict protected reads. Cedar remains authoritative for actions, including Core service operations. For supported organization-wide reads, the backend will bind the Cedar decision and verified organization to the database context. RLS will filter rows before pagination and aggregation. Repositories use SeaORM in the PostgreSQL crate.

The scoped PostgreSQL adapter and RLS migration are under development; HTTP request integration remains incomplete. Restricted transactions bind authority with transaction-local settings. Performance against equivalent explicit filters remains unmeasured. The design adapts [PostGraphile's security approach](https://postgraphile.org/postgraphile/5/security/); the Cedar integration is application-specific.

The data-protection scope covers the application-defined read and write actions, resource IDs, enabled-model conditions, Owner-role exclusions and organization-scoped relationships. Service authorization is separate work. The PostgreSQL-owned `Rls` representation prepares every defined action; the migration is applied and verified locally, and the PostgreSQL adapter applies its settings; HTTP request integration remains pending. Install and enable their RLS policies together with the request-authority bridge. Protected reads use a separate restricted database role that is subject to RLS. Existing sign-in, snapshot rebuilding and service writes retain trusted internal database access; do not expose that access to protected query callers.

## Cedar to RLS

For an organization-wide `provider.read` operation:

```text
Verified credentials and primary session freshness
  → prepare MemberPermission from the current signed snapshot
  → Cedar evaluates provider.read for the member's organization
  → PostgreSQL connection receives trusted decision and organization
  → repository queries providers
  → RLS restricts visible provider rows
```

`RlsSettings::try_from(&MemberPermission)` prepares an immutable permission set using the verified member's current policies and entity ancestry. Direct and group-inherited principal membership is resolved during preparation. Each typed action has separate permit and forbid conditions, including an explicit organization boundary. Missing permits deny access; matching forbids override permits.

Supported conditions cover resource identity and ancestry, entity type, organization and related-entity equality, enabled attributes, and AND/OR/NOT combinations. This covers the current built-in policies and specific-resource grants such as editing model 17 in organization 42. Unsupported expressions fail the complete conversion; they are never ignored or converted into broad permission. Role policy publication must enforce this supported subset before rollout.

`RlsSettings::settings()` borrows the cached serialized `app.organization_id`, `app.rls_version = 1`, and `app.<action name>` entries containing JSON permit/forbid conditions. For example, `app.model.configuration.update` can preserve a grant restricted to `Compallm::Model::"42:17"`. Settings contain prepared data; PostgreSQL does not execute their text as SQL.

Handwritten migrations own table policies, field/operation boundaries, and the SQL predicates consuming this versioned data. They must bind resource/context fields to actual rows and related records, require the active organization, combine permits with OR, and reject matching forbids. They must reject absent, invalid or unknown-version settings. The representation alone does not enforce database access. The registered migration installs a non-inherited restricted role, a private helper schema, permissive operation policies paired with restrictive guards, and explicit organization constraints on eleven tables. Updates check both row versions; column triggers separate configuration, pricing and credential changes and prevent identity or ownership changes. Role policy source is excluded from direct SELECT grants and exposed through a permission-checked helper. A separate helper evaluates model usability without hiding disabled models from ordinary discovery.

Resolve request-dependent grants before acquiring a protected connection. Organization-wide read policies evaluate row-independent decisions through scalar subqueries. Resource-dependent writes interpret prepared conditions for candidate rows, and relationship checks use scoped indexed lookups. There is no per-row Cedar execution. This SQL interpretation can still be expensive; measure it before rollout, alongside query plans, settings overhead and cleanup.

## Migrations and role changes

| Change | Database work |
| --- | --- |
| Introduce a protected read contract | Migrate RLS enablement, SQL policies, grants and supporting indexes. |
| Create/edit roles or change direct/group assignments | Update records and atomically invalidate affected sessions; no RLS DDL per customer rule. |
| Execute a protected read | Establish fresh authority and bind the scoped decision to every connection used. |

Customer Cedar scripts stay in role records and snapshots, not RLS policies. Application roles differ from PostgreSQL connection roles. The [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) governs freshness after changes.

One resource read action covers listing and individual reads. PostgreSQL applies the resource’s SELECT policy to both; read contracts still define safe fields and organization scope.

## Connections and services

Each request enters its own Core `DbContext` scope once; a context and its clones cannot be reused for another request. Startup initializes the default connection once; `DbContext::default()` uses that connection without member authority. `DbContext::current()` fails without an active scope. `.restrict(loader)` registers one asynchronous permission loader; it does not run until protected work requests authority. Restriction registration attaches the membership loader to the context’s existing connection. DbContext stores exactly one connection and the shared membership loader; it does not retain a trusted fallback connection. A second restriction cannot replace it; starting a transaction or executing a query seals the restriction state even when no loader was registered. Clones and nested transactions share the request's loaded result, including failures. The loader must verify identity and session freshness before producing immutable, organization-bound `MemberPermission`. Public requests need no permission; protected work fails closed without it.

`PostgresConnection` contains the shared SeaORM pool, optional transaction state, and a once-initialized optional `Rls`. Creating a DbContext obtains a request-local adapter handle without acquiring a physical connection; independent contexts share the pool but have isolated restriction state. Restricting the context preserves that handle’s identity. `Rls` is a cloneable lazy handle owned by the PostgreSQL crate; Core stores no PostgreSQL types. Its first `get().await` loads membership and converts it to immutable `RlsSettings`, including serialization. Concurrent callers, context clones and nested transactions reuse the same prepared value or error. Cancellation of a waiter preserves the loader future. Registering a restriction does not acquire a physical connection or load permission.

For ordinary PostgreSQL queries, a private `ActiveConnection` guard acquires one physical connection after the lazy settings have loaded. It saves the prior role, marks the connection dirty before attempting any authority change, switches to `compallm_restricted`, and binds all settings in one parameterized batch. SeaORM statements and values execute on that same connection. Trusted queries use the guard without policy setup. Restricted queries on non-PostgreSQL executors reject instead of falling back to trusted execution.

Services obtain `DbContext::current()` when starting work instead of retaining a context in constructors. Nested calls and transactions retain the restriction. Explicitly scope background and spawned tasks. The PostgreSQL crate owns connections, settings, queries and cleanup; Core has no PostgreSQL types.

Prepare authority once per request. Concurrent callers await the same loader; a cancelled waiter does not discard the loader's future. Run authentication and freshness reads using trusted internal database access, without recursively requesting the permission being loaded. Resolve permission before borrowing the protected-query connection. Bind the resulting read decisions to its RLS scope. Concurrent fields cannot change each other's action or organization scope.

Independent queries run concurrently on pool connections; excess work waits. A physical connection executes commands sequentially, so pending operations do not all execute simultaneously. [SeaORM connection pooling](https://www.sea-ql.org/SeaORM/docs/install-and-config/connection/)

The adapter lifecycle is:

```text
borrow pooled connection → bind verified authority → execute query/batch
  → clear authority safely → return connection
```

[PostGraphile pgSettings](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) uses transaction-local settings that reset at completion. For protected reads, explicitly acquire a connection and set the verified request context without starting a read transaction. Successful queries explicitly await clearing the applied setting keys and restoring the prior role before pool reuse. `Drop` cannot await cleanup: while the dirty flag is set it calls SQLx `close_on_drop`, so setup errors, query errors, cleanup errors, panics and cancellation dispose of that connection. The flag clears only after successful cleanup with no further await. Explicit transactions apply the restricted role and settings once using transaction-local configuration; commit or rollback restores them. Never return a connection carrying request authority to the pool.

Separate SET and SELECT calls through SeaORM's pooled DatabaseConnection may use different connections and cannot establish this scope. Measure setup/reset roundtrips, checkout duration and pool waits. Isolate connections for nested or concurrent fields; never hold them across unrelated external calls or reserve one for an entire request.

Give exposed protected tables explicit policies and document public access. Runtime roles must be subject to RLS: superusers and BYPASSRLS roles bypass it; owners normally bypass it unless FORCE RLS applies. Separate deployment privileges.

Provider read includes stored credentials and secret-header values. Role policy source remains separately protected by database privileges. [SELECT policies affect some writes and RETURNING](https://www.postgresql.org/docs/current/sql-createpolicy.html), so settle service role/policy contracts before rollout. Core services must check Cedar before protected effects.

## Performance practices from PostGraphile

- Keep predicates simple; index ownership, relationships, filters and ordering. Foreign keys do not automatically receive indexes. Prefer planner-visible SQL helpers. [Best practices](https://postgraphile.org/postgraphile/5/best-practices/)
- PostGraphile favors table SELECT grants and separate relations at permission boundaries because its generated queries use whole rows. Apply that only to relations whose complete projection is permitted. SECURITY DEFINER helpers bypassing RLS need independent authorization and privilege review.
- Avoid policy functions that receive each row and repeatedly load authority. Compute row-independent values outside the loop and use EXPLAIN to verify reuse. [Function guidance](https://postgraphile.org/postgraphile/5/functions/)
- PostGraphile fixed particular RLS plan regressions using materialized CTEs and reduced duplicate fetches, connections and roundtrips. Inspect our plans; implement caller-scoped batching in Juniper/SeaORM where useful. [Production experience](https://www.postgraphile.org/news/2026-10-28-v5.2-published/)
- Compare EXPLAIN (ANALYZE, BUFFERS), pagination/counts, nested reads, pool occupancy and context-setup latency against explicit filters. RLS does not guarantee faster queries.

## Gates and verification

Denied resource reads return an empty result through row filtering. Writes may also require SELECT permission under PostgreSQL policy composition. Relationship edits use insert/delete, while route edits preserve relationship identities. Verify the prepared permission representation against database policies for both organization-wide and individual-resource access.

Verify that omitted filters cannot expose foreign rows, missing or denied context exposes nothing, and concurrent requests cannot share authority. Direct and group permits and forbids must agree with Cedar. Cover invalidation, errors/cancellation, nested reads, counts, pagination and mutation payloads. PostgreSQL combines permissive policies with OR and restrictive policies with AND. Review policy combinations so another policy cannot widen scope. [PostgreSQL RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
