![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Managing LLM providers

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Providers](https://github.com/Midwess/compallm/wiki/Provider) → Managing LLM providers

LLM provider connections are organization-owned resources. They hold the
base URL and protected credentials Compallm needs to call an
upstream provider without exposing those credentials to organization members.

## Who can manage providers

An authenticated organization **owner** or **administrator** can:

- list the organization's provider connections;
- add an OpenAI, Anthropic, or OpenAI-compatible connection;
- change a connection's non-secret configuration or replace its credential;
- remove a connection from the organization.

An ordinary **member** cannot add, change, or remove provider connections. A
caller must hold the required role in the organization that owns the provider;
being an owner or administrator in another organization does not grant access.

Authorization uses organization membership and role.

## Creation and connection testing

Creation accepts multiple providers for one organization in a single request.
The Core `CreationService` validates entities, detects duplicate provider names
within the submitted batch, and persists providers with their models. The caller
authorizes organization access and encrypts the entity credential before invoking
it. PostgreSQL's organization/name unique
constraint remains the final guard against concurrent conflicting requests.
An application precheck cannot replace that constraint.

Creation does not call upstream providers and never requires a successful
connection test. A saved provider therefore does not imply verified credentials
or a reachable endpoint.

A separate planned connection-test API accepts full connection configuration,
including the credential, without requiring a stored provider ID. An owner or
administrator can test the configuration before deciding to save it. Testing
does not insert or update providers, models, or routes, and does not reserve
provider names. Existing names do not prevent testing. The result applies only
to the submitted configuration at the time of the test.

Connection testing uses concrete provider clients with reused HTTP pools and
bounded timeouts. No database transaction stays open during a provider call.
Responses expose a safe test result without credentials or raw upstream bodies.
The exact probe, possible usage charges, and supported endpoint modes must be
defined before implementing the test API.

The [API contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract) defines registry discovery, provider reads,
atomic batch creation, PUT replacement, PATCH updates, and deletion. Only schemas
and generated clients exist; these operations have no runtime handlers.
Connection testing, request limits, and the identified persistence gaps remain unresolved.

Each connection contains one or more upstream models. Each model requires
explicit input, output, and cache-read prices. Catalog presets may prefill
editable values, but missing, null, or blank rates are invalid. An explicit
zero is a configured free rate; it is never inferred. Changing one model's
price does not affect other models. Submitted rates are stored per provider
model; creation does not resolve missing prices from the catalog.

Provider discovery starts with distinct provider identities, without requiring
a model selection. Choosing a provider scopes model discovery to that
provider's known models. Callers explicitly enable the models they want to
configure and can add text models using OpenAI Completion, OpenAI Response, or
Anthropic operation defaults. Each model owns its editable endpoint path;
server persistence for this model-specific configuration remains planned. Merely viewing
catalog entries does not configure or enable them. Creation submits only the
enabled model definitions; unselected catalog entries remain catalog data.
Every submitted catalog or custom model requires all three explicit prices.

## Core creation contract

The Core service accepts `Provider` entities, not HTTP DTOs or a parallel creation
entity. The provider owns required `api_key: ProviderApiKey`, whose private
value is always encrypted. It supports one provider or a nonempty batch for one
organization, returning the created entities in input order. HTTP adaptation and
credential construction remain caller responsibilities. The Core service and
provider/model insertion are implemented; HTTP integration remains planned.

The caller must authorize owner/admin access and set the parent organization's
positive ID from trusted context. Input provider/model IDs and model ownership
fields are replaced through entity-owned initialization. Provider generates its
ID and delegates to ProviderModel, which generates its ID and receives organization
and provider references from its parent. Names are trimmed with case preserved.
Provider names are unique within the batch and organization; upstream model
names are nonblank and unique within each submitted provider. Upstream identifiers
may contain punctuation and do not use logical-model naming restrictions.

Every provider requires at least one enabled model. Each model supplies its complete
connection and supported service/protocol configuration, distinct capabilities,
positive optional limits, valid thinking controls, and explicit valid pricing.
No connection inheritance or catalog lookup occurs. Availability is preserved.
Connections require a valid HTTP(S) base URL, positive timeout, and valid
authentication placement. Headers must be syntactically valid and unique ignoring
case. Only non-secret headers belong in these entities; secret-header protection
remains unresolved for HTTP integration. Validation errors must not echo values.

Validate the whole batch and generate IDs before writing. For one provider,
`create_many` uses the normal connection scope and opens no transaction. PostgreSQL
inserts that provider and its models in one parameterized statement using a
data-modifying CTE, preserving atomicity if a model fails. For multiple providers,
use one short transaction around the provider insert statements, without reads
or external calls inside it.
PostgreSQL's unique constraint supplies the existing-name and concurrent-conflict
guard; a full provider listing or preliminary name lookup is unnecessary. Any
failure rolls back the batch. Repository insertion persists the entity's model
collection in the same statement; repository relation loading and model
updates remain separate work. Core depends on the existing repository contract
and scoped connection context; SQL and ORM conversions stay in PostgreSQL.

## Viewing, editing, and cloning

Planned provider management opens saved configuration directly for editing.
Save changes is disabled while the values match the saved configuration and
enabled only after an actual change. Reverting every change disables saving
again. Management API reads never return the credential; leaving its replacement
empty
preserves the stored key. Cancel discards edits rather than updating the saved
provider.

Cloning opens a new unsaved provider definition in the same organization. It
copies non-secret connection configuration and configured models, including
explicit prices and availability. The draft name defaults to the source name
followed by ` clone` and remains editable. A new credential is required; cloning
does not expose or copy the stored secret. Saving creates an independent
provider with new identities, using normal creation validation and name-conflict
checks. It does not copy router bindings, usage records, or connection-test
results. Cancel leaves the source unchanged. Provider read/update/clone runtime
integration remains unimplemented.

## Credential boundaries

Provider credentials are write-only from the management interface. Responses
may identify a connection and show its safe configuration, but must not return
the API key or another reusable secret. Logs and client-visible errors must not
contain credentials.

Persistence stores the protected value in `providers.credentials`, an unbounded
`TEXT`. The provider table migration creates it directly and has no credential
backfill. `Provider` owns the encrypted `ProviderApiKey`. Internal repository
reads restore it without decryption; insert and update accept only the provider
entity and persist its encrypted value. An unchanged entity key preserves the
stored ciphertext; replacing it supplies a newly encrypted value. Management
response DTOs omit this field entirely. The entity and credential have no
serialization implementation; credential debug output is always redacted.
Cloning a Core entity copies ciphertext only. Management cloning must require a
new credential rather than returning the internal clone directly.

`ProviderApiKey::new(plaintext, &cipher)` validates the key and encrypts it
immediately. `ProviderApiKey::try_from(value)` validates the version and encoding when
restoring storage; `String::from(key)` extracts ciphertext for persistence. `provider.api_key.read(&cipher)` authenticates
and decrypts a temporary string without changing or caching the entity value.
A malformed, tampered, or wrong-key credential fails with a safe error. There is
no plaintext fallback. Encrypted Core credentials, repository mapping, and
explicit decryption are implemented.

`ProviderCredentialCipher` is a concrete reusable Core helper, supplied explicitly
to key construction and reading. It derives a 256-bit key with HKDF-SHA256 from a
caller-supplied secret of at least 32 bytes. The derivation and authenticated-data
context is `compallm:provider:credentials:v1`, separate from auth-token encryption;
the HKDF expansion label is `credential-encryption`. ChaCha20-Poly1305 encrypts
with a fresh random 12-byte nonce. Storage is `v1.` followed by unpadded base64url
of nonce and authenticated ciphertext. No cipher or plaintext is held by the
entity, and no entity method reads environment or global configuration.

Existing storage values must match this format; malformed or plaintext values
are rejected. This change adds no schema migration or credential backfill.

Replacing a credential accepts a new protected value without revealing the
old value. Removing a provider also removes its model routes; it does not expose
the removed credential.

Deployment key provisioning, key rotation, secret-header storage, and
provider-specific verification remain unresolved. Neither creation nor a prior
successful test guarantees that later
provider requests will succeed.

Availability is controlled by logical models, provider models, and router
bindings. Provider connections have no separate enabled flag.

## Expected behavior

### Authorized management

- **WHEN** an owner or administrator manages a provider owned by their current
  organization
- **THEN** Compallm performs the requested management operation without
  returning the provider credential

### Member denied

- **WHEN** an ordinary member attempts to add, change, or remove a provider
- **THEN** Compallm denies the operation before changing provider data

### Cross-organization access denied

- **WHEN** a caller attempts to manage a provider owned by another organization
- **THEN** Compallm denies the operation even if the caller is an owner or
  administrator elsewhere

## Related pages

- [Provider management decisions](https://github.com/Midwess/compallm/wiki/Provider)
- [Provider creation API contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract)
- [Model management](https://github.com/Midwess/compallm/wiki/Model)
- [Organization and membership](https://github.com/Midwess/compallm/wiki/Organization)
- [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router)
