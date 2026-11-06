# Global provider templates

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Providers](https://github.com/Midwess/compallm/wiki/Provider) → Provider templates

## Decision and scope

Provider templates are application-wide catalog data for quickly preparing a new
provider connection. They belong to no organization or user. A provider template
has model templates, but neither is a configured provider or an executable model.
Choosing a template copies editable defaults; it creates no connection, secret,
model route, or organization resource. Later catalog edits do not overwrite
configuration already copied into an organization.

The PostgreSQL tables are `provider_templates` and `provider_model_templates`.
SeaORM entities live only in the PostgreSQL crate. This schema change adds no
Core entity, repository trait, or domain service. Future read-only API handlers
query a concrete PostgreSQL repository directly and map database entities to
existing registry response contracts. SeaORM queries remain in PostgreSQL.

Schema definitions and migrations are supplied without applying them. Repository
queries, HTTP handlers, and frontend data fetching remain planned. Immutable Rust seed rows in a data migration define 143 providers and 1,273
unique model templates, including static media model definitions. There is no
external JSON seed file or recurring importer. Catalog
imports do not implement provider adapters or authentication.
Future refreshes require reviewed migrations; no runtime network fetch is needed.

## Identity and defaults

Provider template IDs are stable text keys such as `openai`. Model template IDs
are opaque catalog keys scoped by their parent, with composite identity
`(provider_template_id, id)`. The same upstream identifier may occur under
multiple providers. A seed migration inserts providers before their model rows
in one atomic statement. Existing key collisions fail without overwriting data.
Rollback removes unchanged seed models, then unchanged seed providers with no
remaining models, preserving edited templates and later additions. Restoring the
previous non-null URL constraint refuses rollback if retained rows still need
null URLs; the migration transaction leaves those rows intact. IDs support the existing `{ provider, model }` catalog
reference without using organization-owned IDs.

Provider defaults include display name, description, icon key, protocol family,
nullable base URL, and non-secret headers. Missing, account-specific, or
non-HTTP endpoints remain null until configured. The pinned seed has ten such
providers, including Azure, AWS Bedrock, and Cloudflare account-specific routes. An icon key identifies packaged artwork;
missing artwork can use the existing generic fallback. Protocol family is a
catalog hint and does not select the operation of every model.

Model defaults include upstream name, description, supported text operations,
per-operation endpoint paths, capabilities, optional context size, effort-name
mappings, and three optional exact token prices. A model may declare several
operations or none when it cannot be selected in the text-creation flow.
Missing context and prices remain unknown. Explicit zero is a free price; no
missing price becomes zero. Prices are `numeric(20,8)` and nonnegative, matching
the existing price precision. Catalog names retain upstream punctuation and
lengths; configured models still pass the separate shared Rust input rules.

The snapshot includes registry-listed hidden and media providers; it omits
commented-out registry entries and live account-specific model discovery. Static
model lists from provider/media configuration are merged by provider and catalog
ID; duplicate service entries share one catalog row. Media and unsupported native,
OAuth-only, browser, or proprietary transports expose no selectable text operation.
Only declared standard text endpoints compatible with the API-key flow become
operation/path defaults. Shared base path prefixes are preserved when splitting
an endpoint into base URL and relative path.

Limits, capabilities, and token prices use explicit model or exact-ID catalog
metadata; broad name-pattern guesses and generic fallback limits/rates are omitted.
Token prices remain catalog estimates requiring review. Non-token services do not
inherit token prices. OAuth client secrets, cookies, tokens, account headers, and
transport/client identity headers are excluded; only public vendor-version headers
are copied. New providers and catalog corrections require a new migration with their rows
defined directly in Rust; existing migration data is never edited or replayed.
Third-party copyright and license notices remain separate from provider/model data.

JSONB fields retain typed object/array shapes and empty defaults. They are
configuration defaults, not arbitrary upstream payload dumps. All header values
are public non-secret defaults. Templates contain no API key, credentials,
organization/user ownership, availability state, or generic timestamps.

## Reads and relationship

`GET /api/provider-registry` is planned to list provider template summaries
without querying or embedding model rows. `GET /api/provider-registry/{registryId}`
is planned to return one provider template and its model templates. Both read
from the same global tables; request organization does not filter their data.
Authentication policy at the API boundary remains separate from data ownership.
The existing schema-only access requirements remain until runtime integration.

The model table references its provider template with cascade deletion. No
organization-owned provider or model has a foreign key to templates, so removing
a template cannot remove a configured connection, model, binding, or usage record.
Catalog references are provenance only. No template write API is introduced.

See [table definitions](https://github.com/Midwess/compallm/wiki/Database-schema-Provider-templates)
and the [API contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract).
