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
| `Organization` | `Organization` | `organization.read`, `organization.settings.read`, `organization.update`, `organization.delete` target Organization |
| `OrganizationMember` | `Member` | `member.list`, `member.invite` target Organization; `member.read`, `member.remove`, `member.role.assign`, `member.role.unassign` target Member |
| `Provider` | `Provider` | `provider.list`, `provider.create`, `provider.test` target Organization; `provider.read`, `provider.update`, `provider.delete`, `provider.credential.replace` target Provider |
| `ProviderModel` | `ProviderModel` | `provider.model.list`, `provider.model.create` target Provider; `provider.model.read`, `provider.model.update`, `provider.model.delete`, `provider.model.pricing.update` target ProviderModel |
| `Model` | `Model` | `model.list`, `model.create` target Organization; `model.read`, `model.update`, `model.delete`, `model.use`, `model.route.add`, `model.route.update`, `model.route.remove`, `model.pricing.update` target Model |
| `Session` | `Session` | `session.list` targets User; `session.read`, `session.revoke` target Session |

`provider.test` targets the organization because connection testing accepts unsaved
configuration. Per-model route/pricing operations belong to the logical Model;
configured upstream model operations use the provider.model subresource.
Creation and listing target existing containers; they never authorize against a
nonexistent record. Member role assignment includes a typed Role reference in context,
identifying the role being attached or removed. Model route actions require a typed
`providerModel` reference identifying the configured upstream model being bound.
Both relationships must remain inside the target organization.
Authorization to delegate that role remains a separate runtime check.

Organization-owned Core resource types expose an `organization` entity reference
and Organization ancestry. Member and Session also reference `user`; ProviderModel
references `provider` and has Provider ancestry. Existing Model and ProviderModel
availability is represented by `enabled: Bool`. User has Role, Group, and Organization parents;
Group has Role parents; neither Group nor Role can parent another Group. Role and
Group expose organization references. This supports direct and group-derived roles
without representing nested groups. Runtime construction must include only verified-active
memberships in the active organization; schema validation alone cannot prove tenant
isolation or authentic assignment.

## Action semantics and baseline

Every policy() method documents each action's use case, output/field boundary, and
necessary additional checks. Definitions declare vocabulary; they do not enforce
row ownership, field projection, tenant consistency, or grant rules by themselves.

Self account read/update, listing/reading/revoking one's own sessions, and active
organization identity visibility are baseline capabilities independent of assigned
roles. Organization identity includes only safe name/identity data; organization
configuration uses organization.settings.read. User account details are not a
public profile or friend-directory response. Knowing an ID never grants access.
Member list/read exposes only explicitly permitted directory data and is separately
permissioned. No friendship/public-profile relationship is inferred.

Baseline account operations must not be governed by customer-editable role policies,
including broad forbids. Runtime enforcement must select the protected baseline
path separately; combining another permit with a custom forbid cannot preserve
baseline access. No production baseline authorizer or publication validator is
introduced here. Approved scenarios are tested using explicit policy fixtures.

User deletion and organization deletion still require their owning destructive-flow
safeguards; they are not implied by read/update. Session listing targets the User,
while reading/revoking a Session checks its user reference; session management never
returns tokens. Active-organization scope still applies to organization requests.
Provider reads omit credentials and secret header values. Provider updates exclude
credential replacement; complete replacement requires every relevant permission.
Configured-model updates exclude pricing changes, which require
provider.model.pricing.update. Logical-model pricing uses model.pricing.update;
provider-model costs and organization-facing prices remain distinct. Route changes
must verify both ends, consistency, and the allowed upstream-model operation.
Disabled models may be inspected/managed; model.use must enforce availability in
addition to grants. First-release model access remains organization-wide.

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
