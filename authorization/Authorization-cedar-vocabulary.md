# Cedar naming and vocabulary

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Naming and vocabulary

This is the controlled naming reference for future Compallm Cedar schemas and
policies. These are application conventions, separate from
[Cedar language semantics](https://github.com/Midwess/compallm/wiki/Authorization-cedar-rbac-guide).
Reserving a name does not implement a capability or assign it to a built-in role.

## Naming rules

| Element | Convention | Example |
| --- | --- | --- |
| Namespace | One stable application namespace: `Compallm`. | `Compallm::Role` |
| Entity type | Singular PascalCase. | `Organization`, `Provider`, `ApiKey` |
| Entity ID | Immutable, normalized, non-recycled ID encoded as a string. | `Compallm::User::"123"` |
| Scoped entity ID | Organization ID, colon, record ID when database identity is organization-scoped. | `Compallm::Role::"42:7"` |
| Action ID | Lowercase singular resource plus operation, separated by a dot. | `provider.configuration.update`, `role.assign` |
| Subresource action | Optional singular subresource before the final operation. | `provider.credential.replace`, `group.member.add` |
| Attributes/context | camelCase; stable meaning and type per schema. | `visibility`, `currentTime` |
| Entity references | Relationship name without an Id suffix. | `resource.organization`, `resource.owner` |
| Scalar identifiers | Id suffix only for scalar IDs, not entity references. Prefer references for relationships. | `organizationId` |
| Policy ID | Stable identifier unique within the evaluated set, including owning role and stable statement identity. | `role:42:7:statement:abc123` |
| Labels | Editable display text, never policy identity. | `Model operator` |

A policy ID is evaluation metadata, not a role rank. Keep it stable across formatting
and reordering; do not derive statement identity solely from its position.

## Resource vocabulary

| Entity type | Action resource token | Meaning |
| --- | --- | --- |
| `User` | `user` | Global human identity; public profile reads are outside RBAC. |
| `UserAuthentication` | `user.authentication` | Private authentication-method metadata and management, owned by UserAuth. |
| `Organization` | `organization` | Tenant/resource container. |
| `Member` | `member` | A user's membership within one organization. |
| `Role` | `role` | Named set of Cedar policies. |
| `Group` | `group` | Collection of members with assigned roles. |
| `Provider` | `provider` | Configured upstream connection. |
| `Model` | `model` | Organization model resource; distinguish provider-model configuration when specifying its schema. |
| `ProviderModel` | `provider.model` | Configured upstream model beneath a provider. |
| `Session` | `session` | Persisted login session within the active organization. |
| `Conversation` | `conversation` | Conversation resource. |
| `Notebook` | `notebook` | Notebook resource. |
| `Plugin` | `plugin` | Plugin resource. |
| `ApiKey` | `api-key` | Machine credential; the action token remains kebab-case. |
| `Usage` | `usage` | Usage reporting resource/container. |
| `AuditEvent` | `audit` | Audit evidence resource/container. |

Reserved subresource nouns are singular: `credential`, `route`, `pricing`, `source`,
`limit`, `member`, `role`, `model`, `settings`, `profile`, `account`,
`authentication`, `configuration`, `connection`, and `metadata`. A subresource token does not require a new Cedar entity
type; its owning action contract specifies the actual resource and context types.
Human roles remain memberships of `User`, not entity types such as `AdminUser`.

## Operation vocabulary

| Operation | Exact meaning |
| --- | --- |
| `list` | Enumerate resource summaries in a defined container. |
| `read` | Inspect the explicitly named protected data, such as configuration or authentication metadata. |
| `create` | Create a resource within a destination container. |
| `update` | Modify an existing resource's permitted configuration. |
| `delete` | Delete the target resource. |
| `use` | Invoke a model/inference capability. |
| `execute` | Invoke a plugin tool or executable operation. |
| `assign` / `unassign` | Attach/remove a role assignment. |
| `add` / `remove` | Add/remove a relationship, such as group membership; remove does not mean deleting the user. |
| `invite` | Initiate a membership invitation. |
| `share` / `unshare` | Grant/remove a resource-sharing relationship. |
| `install` / `uninstall` | Attach/detach a plugin installation. |
| `test` | Probe submitted connection configuration. |
| `replace` | Replace a credential without reading the previous secret. |
| `revoke` | Invalidate a credential or session's authority. |
| `export` | Produce an export; separate from interactive reading. |

Use `read`, not `view` or `get`; `update`, not `edit`, `modify`, or `configure`.
`use` and `execute` have different targets. `delete`, `remove`, `unassign`, and
`revoke` describe distinct effects. Avoid a generic `manage`: define its individual
operations and aggregate presentation separately. Do not infer permission implications:
`update` does not automatically include `read`, nor `read` include `list`.

## Names must state what they protect

Use the narrowest meaningful object plus operation. A reviewer reading an action
aloud must understand both its effect and protected data without opening code.
Use provider.configuration.read for connection configuration, session.metadata.read
for session metadata, and user.authentication.read for authentication-method
metadata. A method doc explains edge cases; it must not rescue an ambiguous name.
Separate configuration, pricing, credentials, public profiles, and private accounts.

Public user/organization profile reads have no RBAC action. Do not invent user.read,
user.profile.read, organization.read, or organization.profile.read to gate them.
Their public projections do not expose private settings or authentication data.
Review every new action for a real restriction; do not create permissions merely
because an entity supports CRUD. Existing schema declarations are not deployed
policy migrations; preview/persisted source must never be silently rewritten.

## Relationships and request facts

| Name | Type/meaning |
| --- | --- |
| `organization` | Reference to the owning/active `Organization` entity. |
| `owner` | Reference to the owning principal, where ownership is defined. |
| `visibility` | Declared visibility value; allowed values belong to the resource schema. |
| `providerModel` | Typed ProviderModel reference identifying the upstream endpoint of a route change. |
| `currentTime` | Trusted request time with the schema's declared time type. |
| `sourceIp` | Trusted caller address, represented as Cedar `ipaddr`. |
| `mfaVerified` | Boolean derived from authenticated evidence. |

Context field names are reserved vocabulary, not mandatory fields on every action.
Keep organization and ownership on entities; context holds request-specific facts.
Express `own`, `shared`, and organization-wide scope through resource relationships
and conditions rather than adding arbitrary scope suffixes to action names.

## Consistency and publication

The [capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
remains proposed. Reconcile its compound/plural names, scope suffixes, broad manage
operations, and missing list actions with this dictionary before exporting a server
schema. This document does not rename preview fixtures or accepted persisted source.
Do not automatically translate legacy identifiers: an action rename is a reviewed
schema/policy migration with semantic checks, not a display-label change.

Before introducing a term, reuse the dictionary or update it with the term's exact
meaning and resource scope. Then update the owning action contract, schema, generated
browser contract, policy examples, and acceptance fixtures together. Unknown actions
are rejected by schema validation. A new noun, operation, or action-group expansion
requires review; it must not silently broaden existing permissions.

Cedar references: [Naming](https://docs.cedarpolicy.com/bestpractices/bp-naming-conventions.html),
[Business actions](https://docs.cedarpolicy.com/bestpractices/bp-map-actions.html),
[Immutable IDs](https://docs.cedarpolicy.com/bestpractices/bp-mutable-identifiers.html).
