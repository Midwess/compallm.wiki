# Cedar decisions and PostgreSQL row security

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Row security

## Problem and decision

Protected GraphQL reads may call repositories directly. Requiring every caller to remember a Cedar check and an organization filter leaves a bypass when either is omitted. Filtering fetched rows in Rust also complicates pagination, counts and exports.

Use PostgreSQL Row-Level Security (RLS) to enforce protected read scope automatically. Cedar remains authoritative for action decisions and Core services. The backend evaluates supported organization-wide read actions and binds their decisions and verified organization to the database context; RLS restricts rows before pagination and aggregation. Repository queries use SeaORM in the PostgreSQL crate.

This solution is planned. RLS migrations, database roles, scoped settings and query integration are not implemented. Automatic enforcement motivates the design; performance against equivalent explicit filters remains unmeasured. This adapts [PostGraphile's security approach](https://postgraphile.org/postgraphile/5/security/) to our Rust services; PostGraphile does not supply this Cedar integration.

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

Evaluate each required action once per relevant request scope. Preserve explicit forbids and fail closed on preparation/evaluation errors. Frontend values and unchecked role names cannot supply grants. Missing authority grants no access.

Illustrative settings are `app.organization_id = 42` and `app.can_list_providers = true`. PostgreSQL learns their meaning from a SQL policy installed by a migration. They are temporary connection/transaction settings, not new tokens or persistent permission records. RLS trusts the backend setting them; it does not independently verify Cedar or prevent backend code deliberately forging context.

The conceptual provider SELECT predicate is:

```text
row.organization_id equals verified organization
AND trusted provider.list decision is true
```

This compares request-wide authority with row ownership; it does not parse or evaluate Cedar per row. PostgreSQL incorporates visibility into the query plan. Index usage and repeated expression costs still require verification.

## Migrations and role changes

| Change | Database work |
| --- | --- |
| Introduce a protected read contract | Migrate RLS enablement, SQL policies, grants and supporting indexes. |
| Create/edit roles or change direct/group assignments | Update records and atomically invalidate affected sessions; no RLS DDL per customer rule. |
| Execute a protected read | Establish fresh authority and bind the scoped decision to every connection used. |

Customer Cedar scripts remain in role records and snapshots. They are not copied into RLS policies. Application roles differ from PostgreSQL connection roles. The [versioned-session contract](https://github.com/Midwess/compallm/wiki/Authorization-sessions) governs freshness after changes.

Mapping is not one policy per action: PostgreSQL sees SELECT, while list, detail and nested fields may require different actions. Each read contract must map to permitted rows and fields without borrowing broader authority from another field.

## Connections and services

The PostgreSQL crate owns connection acquisition, setting application/reset, queries and failure cleanup. Core stays independent of PostgreSQL types. Public requests retain lazy authentication; protected reads require initialized authority.

[PostGraphile pgSettings](https://postgraphile.org/postgraphile/5/config/overview/#pgsettings) applies settings transaction-locally and resets them at completion. Our lifecycle must isolate concurrent fields, multiple connections, cancellation and pool reuse. Transaction-local settings require an explicit decision against our current write-grouping transaction convention. The connection protocol remains unresolved; session-wide settings without reliable cleanup are insufficient.

Cover every exposed protected table with explicit policies; document public access explicitly. Runtime roles must be subject to RLS: superusers and BYPASSRLS roles bypass it; owners normally bypass it unless FORCE RLS applies. Separate deployment privileges. RLS protects rows; credentials/private columns require safe projections and database privileges, potentially separate relations across permission boundaries. [SELECT policies also affect some writes and RETURNING](https://www.postgresql.org/docs/current/sql-createpolicy.html), so service operations need an explicit role/policy contract before rollout. Cedar remains mandatory before protected service effects.

## Performance practices from PostGraphile

- Keep predicates simple. Index ownership, relationship, filter and ordering columns for actual query shapes. Foreign keys do not automatically receive indexes. Prefer planner-visible SQL helpers where functions are needed. [Best practices](https://postgraphile.org/postgraphile/5/best-practices/)
- PostGraphile favors table SELECT grants and relations split at permission boundaries because generated queries/computed fields use whole rows. Apply that guidance only to safe read relations here; it does not justify granting access to provider secrets. Never bypass RLS with SECURITY DEFINER merely to improve a benchmark; such helpers need independent authorization and privilege review.
- Avoid policy functions receiving each row and loading authority repeatedly. Compute row-independent values outside that loop; verify subquery/helper reuse with EXPLAIN rather than assuming a function executes once. [Function guidance](https://postgraphile.org/postgraphile/5/functions/)
- Inspect actual plans. PostGraphile reported production regressions involving generated SQL and suboptimal RLS; materialized CTEs addressed particular plans. This supports plan investigation, not indiscriminate materialization. [Production experience](https://www.postgraphile.org/news/2026-10-28-v5.2-published/)
- Batch compatible reads and avoid duplicate fetches, connections and roundtrips while preserving caller scope. That release also reports these optimizations; our Juniper/SeaORM stack must implement its own batching.
- Compare EXPLAIN (ANALYZE, BUFFERS), pagination/counts, nested reads, pool occupancy and context-setup latency with equivalent explicit filters. RLS does not guarantee faster queries.

## Gates and verification

Resolve the connection protocol, action-to-query mapping, denied-read behavior (forbidden versus empty result), private-field boundaries and service write interaction. Organization-wide booleans cannot represent individual-resource permits/forbids; those reads require a separately proven scope representation.

Verify omitted filters cannot expose foreign rows, absent/denied context exposes nothing, concurrent requests cannot share authority, and direct/group permits and forbids agree with Cedar. Include invalidation, errors/cancellation, nested reads, counts, pagination and mutation payloads. PostgreSQL permissive policies combine with OR and restrictive policies with AND; review composition so other policies cannot widen scope. [PostgreSQL RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
