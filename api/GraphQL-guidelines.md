# GraphQL design and execution rules

[Home](https://github.com/Midwess/compallm/wiki/Home) → [API reference](https://github.com/Midwess/compallm/wiki/API-reference) → GraphQL guidelines

These conventions govern Compallm GraphQL design. The backend uses Juniper; Genql generates a typed TypeScript query builder from Rust-exported SDL through one Cargo command. Email authentication, session identity, refresh, signout, and role/group creation and metadata reads are implemented; provider runtime operations remain planned. Examples illustrate contract shapes, not implemented endpoints or newly accepted discovery permissions.

## Schema conventions

- Share one schema and endpoint across Portal and external integrations. Organize definitions by domain internally. Expose domain query and mutation objects through `Query` and `Mutation` roots.
- Use PascalCase types, camelCase fields/arguments, and SCREAMING_SNAKE_CASE enum values. Queries use nouns (`provider`, `providers`, `me`); domain mutation objects use action names such as `create` and `update`.
- Define product operations, not a lookup for every database column. Single-resource lookups take identifying arguments. Use descriptive names for distinct views or alternate identifiers; avoid unrelated optional selectors on one field. Nonunique name searches return paginated collections. Specify exact/partial matching, case handling, and visibility before exposure.
- Connect objects through useful relationships. Expose stable identities and navigable resources. Put relationships under their owning access boundary; public metadata never implies access to protected descendants. Expose scoped capability fields when clients need to explain available actions.
- Use string-serialized `ID` values consistently. Include organization scope for local identities and cache keys; never convert u64 IDs to JavaScript numbers. IDs and cursors grant no authority. An optional `Node` interface requires a consistent identity/refetch contract.
- Define separate create/update inputs. Keep target IDs separate for updates; relationship inputs identify both endpoints. Omission preserves values, null clears only permitted fields, and supplied values replace. Distinguish collection replacement from add/remove.
- Prefer typed fields, enums, and documented scalars. Reserve JSON for flexible content. Preserve exact price/integer precision. Choose nullability deliberately: non-null field errors propagate to the nearest nullable parent.
- Return changed objects when clients need them, Boolean for acknowledgements, or payloads for additional metadata. Output permissions apply independently of write permissions. Never return secrets because an input accepted them.
- Describe purpose, scope, defaults, limits, ordering, errors, and side effects. Genql owns generated API types; validation export supplies runtime rules and inferred form values without an independent API interface renderer. Preserve descriptions and scalar mappings.

## Query composition and pagination

Use connections for growing collections when pagination is needed: `edges { cursor node }`, `pageInfo`, and bounded `first`/`after`; add backward pagination when needed. Role and group lists currently use arrays. Existing [member HTTP pagination](https://github.com/Midwess/compallm/wiki/Organization-members#apis-and-shared-queries) remains separate.

Apply scope, permissions, and filters before pagination/counts. Use indexed keyset queries, deterministic ordering, and a unique tie-breaker. Bind cursors to scope, filters, and ordering. Calculate totals only when requested and affordable. Define concurrent-change and batch-lookup ordering/denial behavior.

This illustrative schema uses the verified active organization for provider, member, and role operations. Display-name matching rules remain to be defined. Batch lookups are bounded; this example omits inaccessible identifiers and preserves the order of visible matches.

```graphql
type Query {
  authentication: AuthenticationQuery!
  me: User!
  provider(id: ID!): Provider
  providersByIds(ids: [ID!]!): [Provider!]!
  organization: OrganizationQuery!
}
type User { id: ID!, displayName: String! }
type Provider { id: ID!, name: String!, capabilities: ProviderCapabilities! }
type ProviderCapabilities { canUpdateConfiguration: Boolean! }
type OrganizationQuery {
  get: Organization!
  roles: RoleQuery!
  groups: GroupQuery!
}
type Organization {
  id: ID!
  members(first: Int!, after: String, search: String): MemberConnection!
}
type Member { user: User!, roles: [Role!]! }
type Role { id: ID!, name: String!, description: String! }
type MemberConnection { edges: [MemberEdge!]!, pageInfo: PageInfo! }
type MemberEdge { cursor: String!, node: Member! }
type PageInfo { endCursor: String, hasNextPage: Boolean! }
input RoleUpdateInput { name: String, description: String }
input RoleCreateInput { name: String!, description: String, cedarSource: String! }
input MemberRoleAssignInput { userId: ID!, roleId: ID! }
type Group { id: ID!, name: String!, description: String! }
type RoleQuery { list: [Role!]!, get(id: ID!): Role }
type GroupQuery { list: [Group!]!, get(id: ID!): Group }
type Mutation { authentication: AuthenticationMutation!, organization: OrganizationMutation! }
type AuthenticationQuery { session: Session! }
type Session { id: ID!, userId: ID!, organizationId: ID!, organizationName: String! }
type AuthenticationMutation { sessionRevoke: Boolean! }
type OrganizationMutation { roles: RoleMutation!, groups: GroupMutation! }
type RoleMutation { create(input: RoleCreateInput!): Role!, update(id: ID!, input: RoleUpdateInput!): Role }
type GroupMutation { create(input: GroupCreateInput!): CreatedGroup! }
type CreatedGroup { id: ID!, name: String!, description: String!, roleIds: [ID!]! }
input GroupCreateInput { name: String!, description: String!, roleIds: [String!]! }

```

The following GraphQL examples describe operation semantics. Frontend controllers express selections through Genql typed objects checked with `satisfies QueryGenqlSelection` or the corresponding mutation type; generated code handles query serialization and arguments. Generic client inference alone does not reject every extra property. Select only needed fields and compose related data in one request:

```graphql
query FindMembers($search: String!, $after: String) {
  organization {
    get {
      members(first: 20, after: $after, search: $search) {
        edges { node { user { id displayName } roles { ...RoleSummary } } }
        pageInfo { endCursor hasNextPage }
      }
    }
  }
}
fragment RoleSummary on Role { id name }
```

Variables `{"search":"Alice","after":null}` can match several people; display names do not establish unique identity.

Writes also select their required result:

```graphql
mutation RenameRole($id: ID!, $input: RoleUpdateInput!) {
  organization { roles { update(id: $id, input: $input) { id name } } }
}
```

Variables `{"id":"42:7","input":{"name":"Model operator"}}` preserve the description. The composite ID is illustrative. Reading the result requires permission even after an authorized write.

## Authorization and Rust integration

- Organize query and mutation implementations by domain. Root fields expose domain-specific query and mutation objects. Each entity uses `query.rs` for `pub struct Query` and its `#[graphql_object] impl`, `mutation.rs` for `pub struct Mutation` and its implementation, and `type.rs` for the entity-named struct and its `#[graphql_object] impl`. Query and mutation objects expose operations; entity types expose fields, computed getters, and relationships. Give domain objects distinct GraphQL names such as `RoleQuery` and `RoleMutation`. The HTTP adapter combines a reference to the existing DI container with verified caller identity in a typed `GraphqlContext`. Juniper `FromContext` projections supply individual service/access parameters marked `#[graphql(context)]`. Resolvers do not receive DI, call global DI, or construct services. Follow the [resolver dependency contract](https://github.com/Midwess/compallm/wiki/API-reference#resolver-dependencies).

- Middleware verifies supplied credentials and populates request-local facts without parsing operations or maintaining resolver-name policies. Each protected resolver checks its required verified slot before business effects; public resolvers require none. Keep generic document/execution constraints in the GraphQL endpoint. Authenticate before protected execution and reuse trusted actor context. Preserve the primary freshness lookup and renewal rules in [versioned sessions](https://github.com/Midwess/compallm/wiki/Authorization-sessions).
- Core enforces Cedar actions and actual resource scope for every protected root, relationship, field, and internal entry point. Check both assignment endpoints. Preserve [public profile and account boundaries](https://github.com/Midwess/compallm/wiki/Authorization-core-schema); client capabilities describe server decisions, never grant authority.
- Policy-write inputs carry canonical Cedar source strings validated by Rust. Preserve forbid semantics and Owner safeguards. Commit grant changes and affected-session invalidation together. Define revalidation for combined authority-changing roots or reject those combinations. Subscriptions revalidate before protected delivery.
- Rust/Validify owns normalization and validation. Preserve [shared rules](https://github.com/Midwess/compallm/wiki/Portal-validation) in generated contracts; GraphQL typing alone cannot express them all.

## Execution and delivery

- Queries and nested output resolvers perform no business writes. Batch related reads with request-scoped loaders or set-based queries; avoid a database call per item. Preserve key/result alignment, including missing entries.
- Isolate caches by actor, organization, arguments, and projection. Clear affected loaders after writes and client data after scope changes/signout. Never cache session freshness across requests. Cache parsed documents by schema compatibility; persisted documents cannot bypass authorization or cost limits.
- Bound document/variable sizes, pages, depth, nested lists, aliases, breadth, batches, concurrency, timeouts, and response bytes. Rate-limit by identity and work. Reuse concrete upstream clients and pools, support cancellation, and cache authenticated responses privately or use `no-store`.
- GraphQL serializes root mutation fields, not nested fields. The endpoint accepts one root mutation and one nested operation under authentication. Organization writes allow one nested domain and one operation. These checks include fields from fragments and aliases. Keep dependent writes in short scoped transactions; external calls stay outside. Define concurrency/idempotency. A lost response or failed result field does not prove rollback; never replay writes automatically.
- Use JSON POST and GraphQL response media types; GET is query-only if enabled. Preserve cookie Origin protections and explicit Bearer refresh. Keep credentials out of URLs, persistent browser storage, and logs. Use signed storage transfers for files.
- Inspect partial data and errors. Distinguish authentication, denial, conflict, and unavailable state with safe codes; mask internal details. Use safe GraphQL authentication errors for resolver-level credential requirements; strict ordinary HTTP endpoints may reject before execution; describe expected business failures in operation contracts.
- Evolve additively; deprecate with replacement guidance. Check stored operations for field, enum, nullability, input, permission, and scalar changes. Measure latency percentiles, errors/denials, database calls, batch sizes, upstream work, and response bytes. Verify tenant isolation and denial without side effects.

Before runtime exposure, settle numerical limits, transport/error mappings, scalar encoding, discovery visibility, pagination adapters, trusted-document policy, and subscription/batch renewal contracts.

References: [schema design](https://graphql.org/learn/schema-design/), [pagination](https://graphql.org/learn/pagination/), [authorization](https://graphql.org/learn/authorization/), [batching](https://github.com/graphql/dataloader#batching), [performance](https://graphql.org/learn/performance/), and [HTTP](https://graphql.org/learn/serving-over-http/).
