# Core Cedar schema definitions

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Core schema

## Contract and scope

Core depends directly on `cedar-policy` and owns the application schema. Existing
resource entities implement `SystemPolicy` with `fn policy() -> SchemaFragment`.
The method describes types and actions, despite its name; it never returns permit
or forbid grants. Each SystemPolicy implementation lives in the same Rust source file as its entity
struct definition. Do not introduce a separate policy module for that implementation.
No parallel Action or CedarResource schema-definition framework is introduced.

Each implementation parses its application-owned static Cedar schema once through
`LazyLock` and returns a cloned fragment. Invalid static definitions fail initialization
with a descriptive programmer error, rather than a recoverable per-request result.
Core's `authorization::schema()` assembles and caches the complete schema once;
duplicate definitions and unresolved references fail initialization. Runtime startup
integration is separate: callers must initialize this schema before accepting policy
publication. Untrusted role source remains fallible and is never passed through an
infallible definition parser.

## Resource and action catalog

All names use the [controlled vocabulary](https://github.com/Midwess/compallm/wiki/Authorization-cedar-vocabulary)
and namespace `Compallm`. Actions have principal type `User`; machine-principal and
delegation contracts remain separate. A declared action is not a permission grant.

| Core entity | Cedar type | Actions and resource target |
| --- | --- | --- |
| `User` | `User` | `user.read`, `user.update`, `user.delete` target User |
| `Organization` | `Organization` | `organization.read`, `organization.update`, `organization.delete` target Organization |
| `OrganizationMember` | `Member` | `member.list`, `member.invite` target Organization; `member.read`, `member.remove`, `member.role.assign`, `member.role.unassign` target Member |
| `Provider` | `Provider` | `provider.list`, `provider.create`, `provider.test` target Organization; `provider.read`, `provider.update`, `provider.delete`, `provider.credential.replace` target Provider |
| `ProviderModel` | `ProviderModel` | `provider.model.list`, `provider.model.create` target Provider; `provider.model.read`, `provider.model.update`, `provider.model.delete` target ProviderModel |
| `Model` | `Model` | `model.list`, `model.create` target Organization; `model.read`, `model.update`, `model.delete`, `model.use`, `model.route.add`, `model.route.update`, `model.route.remove`, `model.pricing.update` target Model |
| `Session` | `Session` | `session.list` targets Organization; `session.read`, `session.revoke` target Session |

`provider.test` targets the organization because connection testing accepts unsaved
configuration. Per-model route/pricing operations belong to the logical Model;
configured upstream model operations use the provider.model subresource.
Creation and listing target existing containers; they never authorize against a
nonexistent record. Member role assignment includes a typed Role reference in context,
identifying the role being attached or removed. No other request context is required.
Authorization to delegate that role remains a separate runtime check.

Organization-owned Core resource types expose an `organization` entity reference
and Organization ancestry. Member and Session also reference `user`; ProviderModel
references `provider` and has Provider ancestry. Existing Model and ProviderModel
availability is represented by `enabled: Bool`. User has Role and Group parents;
Group has Role parents; neither Group nor Role can parent another Group. Role and
Group expose organization references. This supports direct and group-derived roles
without representing nested groups. Runtime construction must include only verified
memberships in the active organization; schema validation alone cannot prove tenant
isolation or authentic assignment.

## Boundaries and verification

Role/Group schema types are supporting references, not new business entities,
management actions, or seeded built-in grants. Credential objects, tokens, service
objects, connection configuration, and pricing value objects are not independent
Cedar resources. Conversation, notebook, plugin, API-key, usage, and audit domains
remain outside this increment because no corresponding Core entity exists yet.

The proposed preview catalog remains separate: legacy names are not silently aliased
or rewritten. This increment does not export new browser contracts, change authentication,
implement runtime evaluation, or decide built-in grants, ownership recovery, private
content rules, or delegation ceilings. First-release model grants remain all-model
within the active organization; declarations do not enable a per-model grant feature.

Tests validate exact action targets and contexts, complete fragment composition,
resource relationships, forbidden vocabulary/secrets, unknown actions, and business
examples for role inheritance and permit/forbid conflicts. These fixtures exercise
the schema; they do not establish the production role matrix. Run formatting,
Core/workspace Clippy, and focused offline tests without database startup or migration execution.
