![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Provider management

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Providers](https://github.com/Midwess/compallm/wiki/Provider)

## Status

Decision status: Organization ownership, management authorization, and provider
availability, batch creation, and optional connection testing are accepted;
encrypted credentials on the Core entity are accepted; key provisioning,
rotation, secret headers, and provider-specific verification remain unresolved.
Provider credentials use PostgreSQL `TEXT` named `credentials`.
It stores an opaque encrypted string because upstream calls require recovery of
the API key. The provider table migration creates this column directly; the
versioned authenticated-encryption format is specified in
[credential boundaries](https://github.com/Midwess/compallm/wiki/Provider-management#credential-boundaries).
Deployment key provisioning and rotation remain unresolved.
Each provider model requires explicit input, output, and cache-read prices.
Catalog presets may prefill editable prices; creation never infers missing
rates or substitutes zero.
Global [provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates) supply reusable catalog defaults without
organization/user ownership. Their read-only API queries a concrete PostgreSQL
repository directly, with no Core service. Provider discovery lists provider identities independently of their models.
After choosing a provider, callers choose enabled models from that provider's
catalog and may add custom model definitions with explicit prices.
Implementation status: Persistence schema and repository implemented. The Core
provider entity represents its associated provider models, but repository
relation loading, HTTP handlers, and provider integrations are not implemented.
Core entity-based creation and provider/model insertion are implemented.
Entity-owned encrypted credentials and explicit decryption are implemented.
The library provides a consumer-controlled provider form
with creation, saved-configuration, and clone previews; see [component integration](https://github.com/Midwess/compallm/wiki/Portal-add-provider#controller-integration).
Provider models use their table migration's diagram-aligned service/protocol
and typed JSONB configuration. Its schema-only transition is defined in
[provider-model storage](https://github.com/Midwess/compallm/wiki/Model-models-and-providers#provider-model-storage).

Provider connections belong to one organization. An authenticated owner or
administrator may manage the LLM providers in that organization. Ordinary
members cannot add, change, or remove provider connections, and a role in one
organization grants no access to providers in another organization.

Core `provider::CreationService` accepts the existing `Provider` entity with
its models and required encrypted `api_key: ProviderApiKey`. Single and batch
creation share validation. SeaORM inserts each provider and its model collection in a short scoped
transaction; multiple providers share the caller’s transaction. The caller authorizes owner/admin access and sets the organization
from trusted context. The service invokes entity-owned initialization for fresh identities; Provider
delegates to ProviderModel and derives model ownership from its parent. Creation makes no upstream calls. See
[the Core creation contract](https://github.com/Midwess/compallm/wiki/Provider-management#core-creation-contract).

A separate planned API accepts complete unsaved connection configuration and
tests it without inserting or updating any provider. Testing is optional and
can happen before creation. It validates connection fields and organization
access, but does not check provider-name uniqueness. Concrete provider clients
perform upstream requests using reused pools and bounded timeouts, outside
database transactions. Subscription integration remains separate. See
[Managing providers](https://github.com/Midwess/compallm/wiki/Provider-management) for the authorized behavior and credential
boundaries.

The provider connection schema stores connection settings, headers, and
credentials. Availability belongs to logical models, provider models, and router
bindings; it has no provider-wide enabled flag.

Saved-provider viewing and editing keep credentials write-only. Cloning prepares
an independent unsaved definition from non-secret configuration and model rates,
requires a new key, and does not copy routes, usage, or test results. See
[viewing, editing, and cloning](https://github.com/Midwess/compallm/wiki/Provider-management#viewing-editing-and-cloning).
These management flows remain planned for runtime integration.

## Authorization integration

The accepted [permission architecture](https://github.com/Midwess/compallm/wiki/Authorization)
requires Core provider operations to authorize a server-verified actor against the
actual organization and action. The entity remains the business input; actor
context is separate. This enforcement is planned and replaces reliance on callers
remembering role checks when implemented. Provider credential decryption remains
an internal integration capability, never a management response field.

## Consequences

Stateless field validators and their contract exporters live in
`compallm_utils::input`. Core composes these helpers to enforce provider/model
invariants; contract types use the same helpers for request validation and export.

Provider persistence and services require organization scope. The repository
only executes requested data operations and maps database outcomes; provider
counts, query limits, and other business validation belong to the
workflow that invokes it. The library assigns each text model its selected operation and editable endpoint
path; provider identity supplies connection defaults. Server integration must
validate the operation/path combination. Typed service/protocol, connection, headers, limits, thinking, and pricing
persistence is implemented. Translating the frontend operation/path and
effort-name mappings into that configuration remains planned. Internal provider
reads retain encrypted credentials on the entity. Decryption
requires an explicit cipher through `provider.api_key.read(&cipher)`; API
responses omit the credential and logs redact it.
Provider persistence retains connection configuration without applying routing policy.
Credential persistence maps the existing `ProviderApiKey` storage value to
`credentials`. Migration execution requires a separate explicit instruction.

## Open questions

Deployment key provisioning, rotation, secret-header protection, and
provider-specific integration behavior remain unresolved.

The [API contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract) defines registry list/detail and provider
list/detail, batch creation, PUT replacement, PATCH updates, and deletion. Rust
schemas and generated consumer contracts do not register runtime handlers.
Connection testing, deployment key configuration, and request-size limits remain
planned. A successful connection test is a result for the submitted configuration
at that moment, not a requirement or guarantee for later creation or inference.

## Related pages

- [Managing providers](https://github.com/Midwess/compallm/wiki/Provider-management)
- [Provider creation API contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract)
- [Models and providers](https://github.com/Midwess/compallm/wiki/Model-models-and-providers)
- [Model management](https://github.com/Midwess/compallm/wiki/Model)
- [Organization and membership](https://github.com/Midwess/compallm/wiki/Organization)
