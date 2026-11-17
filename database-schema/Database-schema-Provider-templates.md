# Database schema: provider templates

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Provider templates

Global catalog data with no organization or user ownership. The migrations define
these tables and apply reviewed catalog corrections without network access. See [provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates)
for read boundaries, copying behavior, and unresolved catalog maintenance.

## provider_templates

| Column | PostgreSQL type | Contract |
| --- | --- | --- |
| `id` | `text` | Primary key; nonblank stable catalog key. |
| `name` | `varchar(120)` | Required nonblank display name. |
| `description` | `text` | Optional provider description. |
| `logo_path` | `text` | Required root-relative path to downloaded provider artwork. |
| `protocol` | `text` | Required `openai_compatible`, `anthropic`, or `provider_specific`. |
| `base_url` | `varchar(512)` | Nullable base URL default. Unknown or account-specific URLs remain null; full URL validation applies when configuring a connection. |
| `headers` | `jsonb` | Required object, default `{}`; public non-secret header defaults only. |
| `source_refs` | `jsonb` | Required array of field-level source references. |
| `field_metadata` | `jsonb` | Required object describing missing/conditional field values and reasons. |
| `authentication` | `jsonb` | Required object describing methods and operation-specific placement, prefixes, and adapter requirements. |
| `endpoint_requirements` | `jsonb` | Required object describing fixed, account-specific, or unresolved configuration. |

## provider_model_templates

| Column | PostgreSQL type | Contract |
| --- | --- | --- |
| `provider_template_id` | `text` | Required parent reference and first primary-key column. |
| `id` | `text` | Required nonblank catalog model key; second primary-key column. |
| `upstream_model_id` | `text` | Required exact upstream request identifier; independent of catalog identity. |
| `display_name` | `text` | Optional readable label; clients may fall back to the upstream identifier. |
| `source_refs` | `jsonb` | Required array of field-level source references. |
| `field_metadata` | `jsonb` | Required object describing missing/conditional field values and reasons. |
| `description` | `text` | Optional model description. |
| `protocols` | `jsonb` | Required array of supported text operations; default `[]`. |
| `paths` | `jsonb` | Required object mapping operation names to endpoint paths; default `{}`. Missing paths use operation defaults when preparing a draft. |
| `capabilities` | `jsonb` | Required declared capability array; default `[]`. |
| `max_context_tokens` | `bigint` | Optional positive total context size, at most 4,294,967,295. |
| `max_input_tokens` | `bigint` | Optional separate positive input limit, at most 4,294,967,295; never used to infer context size. |
| `max_output_tokens` | `bigint` | Optional separate positive output limit, at most 4,294,967,295. |
| `effort_mapping` | `jsonb` | Required object of effort-name defaults; default `{}`. |
| `input_price` | `numeric(20,8)` | Optional nonnegative USD per million input tokens. |
| `output_price` | `numeric(20,8)` | Optional nonnegative USD per million output tokens. |
| `cached_price` | `numeric(20,8)` | Optional nonnegative USD per million cache-read tokens. |

The composite primary key is `(provider_template_id, id)`, and its leading
provider column supports provider-detail lookup without an extra index.
`provider_model_templates_provider_template_id_fkey` references
`provider_templates(id)` with `ON DELETE CASCADE` and `ON UPDATE NO ACTION`.
Object and array checks enforce JSONB container shapes. Templates store no
credentials, owner IDs, or generic creation/update timestamps. Nullable prices
have no default, so SQL null remains distinct from an explicit zero.

## Source reference shape

A source reference contains `kind` (`repository` or `web`), `url`, nullable `revision` (repository commit or web snapshot checksum),
`fields`, `status` (`imported`, `estimate`, or `verified`), and an optional `note`.
Repository URLs are pinned when importing a snapshot. Notes preserve conditions such as
peak/off-peak pricing. Source references are provenance; they do not grant authority.

The catalog correction migration checks the expected before/after snapshots and SELECT grants,
holds catalog locks during changes, and rejects conflicting edits during apply or rollback.
The restricted application role receives SELECT only. Configured organization providers,
credentials, models, routes, and usage remain independent of catalog updates.

## Missing and conditional values

`field_metadata` maps a field name to an object containing `status` and `reason`.
Optional `conditions` preserves structured price multipliers; `published_usd_per_million`
retains an unrepresentable decimal. Status values currently include `unknown`, `account_specific`,
`subscription_based`, `variable`, `unsupported_precision`, `standard_input_rate`, `conditional`,
`requires_authentication`, `unconfigured`, `not_applicable`, `unpublished`, `no_public_endpoint`,
`migration_required`, `credit_based`, `deprecated`, and `client_restricted`.
Null remains distinct from zero. A subscription quota, router price sentinel, or absent source
field never becomes a fixed free price. Missing input/output/context limits remain separate.

Public-page data and endpoint records preserve their source hashes. Displayed billing-ratio
prices remain conditional on the documented conversion, display precision, group, and tiers.
A cached rate is copied only from an exact numeric source or an explicit billing rule.
Unknown values are still incomplete when a source attempt or explanatory status is recorded.

`field_metadata.routing` preserves provider-scoped endpoint specifications using explicit units.
A numeric input/output cap is promoted only when every listed route publishes the same value.
Native service prices and embedding dimensions remain labeled with their own units. Required
session headers and client admission restrictions are conditions, not fabricated static headers.
