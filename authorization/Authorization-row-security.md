# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Problem and decision

Protected GraphQL reads may call repositories directly. Omitting a Cedar check or organization filter can expose data. Filtering fetched rows also complicates pagination, counts and exports.

PostgreSQL Row-Level Security (RLS) will restrict protected reads. Cedar remains authoritative for actions, including Core service operations. For supported organization-wide reads, the backend will bind the Cedar decision and verified organization to the database context. RLS will filter rows before pagination and aggregation. Repositories use SeaORM in the PostgreSQL crate.

RLS migrations, roles, scoped settings and query integration are planned. Performance against equivalent explicit filters remains unmeasured. The design adapts [PostGraphile's security approach](https://postgraphile.org/postgraphile/5/security/); the Cedar integration is application-specific.

The initial scope covers the organization-wide `member.list`, `role.list`, `group.list`, `provider.list` and `model.list` actions. Install and enable their RLS policies together with the request-authority bridge. Protected reads use a separate restricted database role that is subject to RLS. Existing sign-in, snapshot rebuilding and service writes retain trusted internal database access; do not expose that access to protected query callers.

## Cedar to RLS

For an organization-wide `provider.list` operation:

```text
Verified credentials and primary session freshness
  → prepare MemberPermission from the current signed snapshot
  → Cedar evaluates provider.list for the member's organization
  → PostgreSQL connection receives trusted decision and organization
  → repository queries providers
  → RLS restricts visible provider rows
```

Evaluate each required action once per request scope. Preserve explicit forbids; deny missing authority and policy preparation or evaluation failures. Frontend values and unchecked role names cannot grant access.

Rust could set `app.organization_id = 42` and `app.can_list_providers = true` on the connection. A migration would install a SQL policy that reads these temporary settings. PostgreSQL trusts the backend and cannot detect a deliberately false Cedar decision.

The conceptual provider SELECT predicate is:

```text
row.organization_id equals verified organization
AND trusted provider.list decision is true
```

PostgreSQL incorporates this condition into the query plan without evaluating Cedar per row. Check the plan for index use and repeated expression costs.

## Migrations and role changes

| Change | Database work |
| --- | --- |
| Introduce a protected read contract | Migrate RLS enablement, SQL policies, grants and supporting indexes. |
| Create/edit roles or change direct/group assignments | Update records and atomically invalidate affected sessions; no RLS DDL per customer rule. |
| Execute a protected read | Establish fresh authority and bind the scoped decision to every connection used. |

Customer Cedar scripts stay in role records and snapshots, not RLS policies. Application roles differ from PostgreSQL connection roles. The [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) governs freshness after changes.

PostgreSQL sees SELECT commands, while list, detail and nested fields may require different Cedar actions. Each read contract must specify permitted rows and fields without borrowing broader authority from another field.

## Connections and services

The PostgreSQL crate owns connections, settings, queries and failure cleanup. Core remains independent of PostgreSQL types. Public requests retain lazy authentication; protected reads require initialized authority.

Prepare authority once per request. Borrow a pooled connection for a protected query or small compatible batch, then return it. Do not reserve one per user or entire HTTP/GraphQL request.

Independent queries run concurrently on pool connections; excess operations wait. Each physical connection executes commands sequentially, so thousands of pending operations do not imply thousands executing at once. [SeaORM connection pooling](https://www.sea-ql.org/SeaORM/docs/install-and-config/connection/)

The intended lifecycle is:

```text
borrow pooled connection → bind verified authority → execute query/batch
  → clear authority safely → return connection
```

[PostGraphile pgSettings](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) uses transaction-local settings that reset at completion. For protected reads, explicitly acquire a connection, set the verified request context and reset it before release without starting a read transaction. If setup, execution or reset fails or is cancelled, discard the connection unless cleanup has completed. Never return a connection carrying request authority to the pool.

Separate SET and SELECT calls through SeaORM's pooled DatabaseConnection may use different connections and cannot establish this scope. Measure setup/reset roundtrips, checkout duration and pool waits. Isolate connections for nested or concurrent fields; never hold them across unrelated external calls or reserve one for an entire request.

Give exposed protected tables explicit policies and document public access. Runtime roles must be subject to RLS: superusers and BYPASSRLS roles bypass it; owners normally bypass it unless FORCE RLS applies. Separate deployment privileges.

Credentials and private columns also need safe projections and database privileges; permissions may require separate relations. [SELECT policies affect some writes and RETURNING](https://www.postgresql.org/docs/current/sql-createpolicy.html), so settle service role/policy contracts before rollout. Core services must check Cedar before protected effects.

## Performance practices from PostGraphile

- Keep predicates simple. Index ownership, relationship, filter and ordering columns for the queries we run. Foreign keys do not automatically receive indexes. Prefer SQL helpers the planner can inspect when functions are needed. [Best practices](https://postgraphile.org/postgraphile/5/best-practices/)
- PostGraphile favors table SELECT grants and relations split at permission boundaries because its generated queries and computed fields use whole rows. Apply that guidance only to safe read relations; do not grant access to provider secrets. A SECURITY DEFINER helper that bypasses RLS needs independent authorization and privilege review, not merely a faster benchmark.
- Avoid policy functions that receive each row and repeatedly load authority. Compute values that do not depend on the row outside that loop. Use EXPLAIN to check whether a subquery or helper is reused. [Function guidance](https://postgraphile.org/postgraphile/5/functions/)
- Inspect actual plans. PostGraphile reported production regressions involving generated SQL and suboptimal RLS policies; materialized CTEs fixed particular plans. Investigate our plans before choosing that technique. [Production experience](https://www.postgraphile.org/news/2026-10-28-v5.2-published/)
- Batch compatible reads and avoid duplicate fetches, connections and roundtrips while preserving caller scope. PostGraphile reports these optimizations; our Juniper/SeaORM stack needs its own batching.
- Compare EXPLAIN (ANALYZE, BUFFERS), pagination/counts, nested reads, pool occupancy and context-setup latency with equivalent explicit filters. RLS does not guarantee faster queries.

## Gates and verification

Before exposing protected queries, resolve denied-read behavior (forbidden versus empty result), private-field boundaries and service write interaction. Organization-wide booleans cannot represent permits and forbids for individual resources. Those reads need a separately proven scope representation.

Verify that omitted filters cannot expose foreign rows, missing or denied context exposes nothing, and concurrent requests cannot share authority. Direct and group permits and forbids must agree with Cedar. Cover invalidation, errors/cancellation, nested reads, counts, pagination and mutation payloads. PostgreSQL combines permissive policies with OR and restrictive policies with AND. Review policy combinations so another policy cannot widen scope. [PostgreSQL RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
