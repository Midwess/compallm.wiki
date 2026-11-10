# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Problem and decision

Protected GraphQL reads may call repositories directly. Omitting a Cedar check or organization filter can expose data. Filtering fetched rows also complicates pagination, counts and exports.

PostgreSQL Row-Level Security (RLS) will restrict protected reads. Cedar remains authoritative for actions, including Core service operations. For supported organization-wide reads, the backend will bind the Cedar decision and verified organization to the database context. RLS will filter rows before pagination and aggregation. Repositories use SeaORM in the PostgreSQL crate.

The scoped PostgreSQL adapter and RLS migration are under development; HTTP request integration and restricted transactions remain incomplete. Performance against equivalent explicit filters remains unmeasured. The design adapts [PostGraphile's security approach](https://postgraphile.org/postgraphile/5/security/); the Cedar integration is application-specific.

The initial scope covers the organization-wide `member.read`, `role.read`, `group.read`, `provider.read` and `model.read` actions. Install and enable their RLS policies together with the request-authority bridge. Protected reads use a separate restricted database role that is subject to RLS. Existing sign-in, snapshot rebuilding and service writes retain trusted internal database access; do not expose that access to protected query callers.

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

Evaluate supported organization-wide read actions lazily once per request scope and bind their decisions to each protected connection. Callers do not select an action for individual reads. Preserve explicit forbids; deny missing authority and policy preparation or evaluation failures. Frontend values and unchecked role names cannot grant access.

Rust could set `app.organization_id = 42` and `app.can_read_providers = true` on the connection. A migration would install a SQL policy that reads these temporary settings. PostgreSQL trusts the backend and cannot detect a deliberately false Cedar decision.

The conceptual provider SELECT predicate is:

```text
row.organization_id equals verified organization
AND trusted provider.read decision is true
```

PostgreSQL incorporates this condition into the query plan without evaluating Cedar per row. Check the plan for index use and repeated expression costs.

## Migrations and role changes

| Change | Database work |
| --- | --- |
| Introduce a protected read contract | Migrate RLS enablement, SQL policies, grants and supporting indexes. |
| Create/edit roles or change direct/group assignments | Update records and atomically invalidate affected sessions; no RLS DDL per customer rule. |
| Execute a protected read | Establish fresh authority and bind the scoped decision to every connection used. |

Customer Cedar scripts stay in role records and snapshots, not RLS policies. Application roles differ from PostgreSQL connection roles. The [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) governs freshness after changes.

One resource read action covers listing and individual reads. PostgreSQL applies the resource’s SELECT policy to both; read contracts still define safe fields and organization scope.

## Connections and services

Each request enters its own Core `DbContext` scope once; a context and its clones cannot be reused for another request. Startup initializes the default connection once; `DbContext::default()` uses that connection without member authority. `DbContext::current()` fails without an active scope. `.restrict(loader)` registers one asynchronous permission loader; it does not run until protected work requests authority. A second restriction cannot replace it. Clones and nested transactions share the request's loaded result, including failures. The loader must verify identity and session freshness before producing immutable, organization-bound `MemberPermission`. Public requests need no permission; protected work fails closed without it.

Services obtain `DbContext::current()` when starting work instead of retaining a context in constructors. Nested calls and transactions retain the restriction. Explicitly scope background and spawned tasks. The PostgreSQL crate owns connections, settings, queries and cleanup; Core has no PostgreSQL types.

Prepare authority once per request. Concurrent callers await the same loader; a cancelled waiter does not discard the loader's future. Run authentication and freshness reads using trusted internal database access, without recursively requesting the permission being loaded. Resolve permission before borrowing the protected-query connection. Evaluate its action, bind the resulting RLS scope, and return the connection after cleanup. Concurrent fields cannot change each other's action or organization scope.

Independent queries run concurrently on pool connections; excess work waits. A physical connection executes commands sequentially, so pending operations do not all execute simultaneously. [SeaORM connection pooling](https://www.sea-ql.org/SeaORM/docs/install-and-config/connection/)

The intended lifecycle is:

```text
borrow pooled connection → bind verified authority → execute query/batch
  → clear authority safely → return connection
```

[PostGraphile pgSettings](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) uses transaction-local settings that reset at completion. For protected reads, explicitly acquire a connection and set the verified request context without starting a read transaction. The current adapter closes each used connection on drop, including after successful queries; pool reuse remains to be implemented. If setup or execution fails or is cancelled, the connection is discarded. Never return a connection carrying request authority to the pool.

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

Denied resource reads return an empty result through row filtering. Resolve service write interaction before exposing protected queries. Organization-wide booleans cannot represent permits and forbids for individual resources. Those reads need a separately proven scope representation.

Verify that omitted filters cannot expose foreign rows, missing or denied context exposes nothing, and concurrent requests cannot share authority. Direct and group permits and forbids must agree with Cedar. Cover invalidation, errors/cancellation, nested reads, counts, pagination and mutation payloads. PostgreSQL combines permissive policies with OR and restrictive policies with AND. Review policy combinations so another policy cannot widen scope. [PostgreSQL RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
