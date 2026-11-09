# GraphQL design and execution rules

[Home](https://github.com/Midwess/compallm/wiki/Home) → [API reference](https://github.com/Midwess/compallm/wiki/API-reference) → GraphQL guidelines

Use these Compallm conventions when defining GraphQL contracts and operations. GraphQL runtime integration is not implemented. Migration scope, libraries, and numerical execution budgets remain open; existing HTTP/OpenAPI contracts continue to describe current behavior.

Start every design with Railway's current public schema, official documentation, or public code. Cite the closest operation and explain the adaptation. If no equivalent exists, label the proposal a Compallm extension and use official GraphQL guidance with accepted domain rules. Separate observations from inference; an absent Railway field is not a prohibition. The rules below combine these sources and are not all Railway rules.

## Schema and contracts

1. Model business resources and useful relationships. Keep root lookups on `Query` and business commands on `Mutation`; avoid exposing database tables or generic command dispatchers.
2. Use PascalCase types, camelCase fields/arguments, and SCREAMING_SNAKE_CASE enum values. Queries use nouns (`role`, `roles`); mutations use resource plus operation (`roleCreate`, `groupMemberAdd`). Reuse the [action vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary) without treating names as authorization.
3. Use stable string-serialized `ID` values consistently. Never convert Rust u64 identities to JavaScript numbers. Include organization scope when identifying organization-local records and cache entries; ID opacity does not establish permission.
4. Prefer typed objects, inputs, enums, and unions over arbitrary JSON. Specify custom scalar formats and coercion. Represent exact prices and large integers without floating-point loss.
5. Define separate create/update inputs containing only caller-editable fields. Updates distinguish omission (preserve), explicit null (clear only where permitted), and a value (replace). Define collection replacement separately from add/remove commands.
6. Rust owns normalization, Validify constraints, domain rules, and exported contracts. Generate operation variables/results and preserve descriptions in TypeScript JSDoc. Schema typing alone cannot export all validation; preserve [shared validation](https://github.com/Midwess/compallm/wiki/Portal-validation) explicitly.
7. Choose nullability deliberately. Non-null fields propagate failures to the nearest nullable parent. Specify absent, forbidden, and failed-field behavior; use safe public projections rather than making confidential fields universally readable.
8. Describe every operation's purpose, scope, permissions, defaults, limits, ordering, side effects, and errors. Keep client selections explicit; avoid fragments that routinely fetch every field.

## Reads and pagination

9. Queries and nested output resolvers perform no business writes. Fetch only requested expensive relationships and fields; avoid loading whole aggregates for small projections.
10. Use cursor connections for new unbounded GraphQL collections: `edges { cursor node }` and `pageInfo { endCursor hasNextPage }`, with bounded `first`/`after`. Small, explicitly bounded collections may use arrays. Existing [member HTTP pagination](https://github.com/Midwess/compallm/wiki/Organization-members#apis-and-shared-queries) remains a separate contract.
11. Apply organization scope, permissions, and filters before pagination or counts. Use indexed keyset queries with deterministic ordering and a unique tie-breaker. Bind opaque cursors to scope, filters, and ordering; cursors confer no access.
12. Compute totals only when requested and affordable. Document concurrent-change behavior and batch-lookup denial semantics; missing or forbidden items must not reveal another organization's records.

## Authorization and mutations

13. Authenticate and check session freshness before protected execution. Reuse one trusted actor context within an ordinary request; Core services enforce Cedar actions and actual resource scope across HTTP, nested, and internal entry points. Follow [versioned sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions).
14. Authorize every protected root, relationship, and sensitive field through the owning business rules. Check both ends of assignment operations. Schema directives and client capabilities cannot replace Core enforcement; public profiles and protected account baselines retain their [separate boundaries](https://github.com/Midwess/compallm/wiki/Authorization-core-schema).
15. Use purpose-built mutations for distinct permissions, such as policy publication, role assignment, and credential replacement. Grant changes and affected-session invalidation commit together; preserve Cedar forbid semantics and Owner protections.
16. Return an operation-specific payload with the authorized changed resource or deleted identity and typed expected business failures. Return success only after commit. Payload selections require their own read permission; a post-commit field failure must not trigger automatic mutation replay.
17. Serial root mutation execution is not a transaction. Group dependent writes in a short Core operation using scoped persistence; external calls stay outside transactions. Define atomicity, concurrency, and idempotency per command. Network failure does not prove rollback.
18. After writes, clear or prime affected loaders and refresh capabilities. Before allowing combined authority-changing roots, define same-request revalidation or reject such combinations; later roots must not reuse invalidated authority. Subscriptions must revalidate before protected event delivery.

## Efficient execution

19. Batch related reads using request-scoped loaders or set-based repository queries. Preserve input-key/result alignment, including missing entries. An N+1 query means one parent query followed by a query per returned item; prevent this on nested lists.
20. Isolate loader caches by actor, organization, arguments, and projection. Never share permission-sensitive cached values between callers or cache session freshness across requests. Bound cache lifetime and clear client data on signout or organization changes.
21. Reuse concrete external-service clients and pools. Bound resolver concurrency, database/upstream timeouts, response size, and cancellation. One GraphQL HTTP request does not guarantee one database query or coherent reads.
22. Before execution, bound document/variable sizes, depth, nested-list expansion, aliases, root breadth, and estimated cost using requested page sizes. Bound transport batches and charge rate limits by work and identity; depth or request count alone is insufficient.
23. Cache parsed/validated documents against schema compatibility. Persisted documents can reduce transport/parsing overhead; automatic registration is not an allowlist. Trusted-document policy must distinguish Portal from external clients and never bypass permissions or cost checks.
24. Keep authenticated responses private or `no-store`; cache public results only with correct identity and variable keys. Compress appropriate responses. Use direct signed-storage uploads for files instead of embedding binary data in GraphQL.

## Transport, errors, and verification

25. Name client operations, pass values as variables, and use `operationName` to select one operation from a multi-operation document. Keep credentials out of URLs, persisted browser storage, operation names, and logs.
26. Support JSON POST for queries/mutations and GraphQL response media types. GET, if enabled, executes queries only. Preserve cookie Origin protections and explicit Bearer refresh before execution; changing transport does not relax authentication rules.
27. Distinguish request failures from execution errors and partial data. Specify stable machine codes for unauthenticated, forbidden, conflict, and unavailable state; mask internal details. Expected business failures belong in typed payloads. Clients inspect both data and errors, not HTTP status alone.
28. Evolve additively and deprecate with replacement guidance. Review schema diffs against stored client operations; enum additions, nullability changes, required inputs, permission changes, and scalar semantics need compatibility review.
29. Measure operation latency percentiles, errors/denials, database calls, loader batch sizes, upstream work, response bytes, and estimated versus actual cost without recording secrets. Verify real allow/deny flows, tenant isolation, bounded nested reads, and denial without side effects.

Before runtime exposure, settle migration scope, scalar/identity encoding, client/error mappings, pagination adapters, batch and subscription renewal behavior, trusted-document policy, and measured numerical budgets. This guide does not select libraries or authorize implementation.

## Sources and application

Railway references: [schema explorer](https://railway.com/graphiql), [query conventions](https://docs.railway.com/integrations/api/graphql-overview), [SDK generation](https://github.com/railwayapp/railway-ts-sdk/blob/main/codegen.ts), and [resource access boundaries](https://docs.railway.com/enterprise/environment-rbac). Its public schema includes `userProfile(username: String!)`; display-name search would be a Compallm extension requiring explicit matching and visibility rules, returning a paginated collection unless uniqueness is guaranteed.

GraphQL guidance supports [schema/nullability](https://graphql.org/learn/schema-design/), [pagination](https://graphql.org/learn/pagination/), [business authorization](https://graphql.org/learn/authorization/), [batch loading](https://github.com/graphql/dataloader#batching), [performance](https://graphql.org/learn/performance/), [demand control](https://graphql.org/learn/security/), [HTTP](https://graphql.org/learn/serving-over-http/), [errors](https://graphql.org/learn/error-handling/), and [uploads](https://graphql.org/learn/file-uploads/).
