# Database schema: provider templates

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Provider templates

Global catalog data with no organization or user ownership. The migrations define
these tables without running them. See [provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates)
for read boundaries, copying behavior, and unresolved catalog maintenance.

## provider_templates

| Column | PostgreSQL type | Contract |
| --- | --- | --- |
| `id` | `text` | Primary key; nonblank stable catalog key. |
| `name` | `varchar(120)` | Required nonblank display name. |
| `description` | `text` | Optional provider description. |
| `icon_key` | `text` | Optional key for packaged provider artwork. |
| `protocol` | `text` | Required `openai_compatible`, `anthropic`, or `provider_specific`. |
| `base_url` | `varchar(512)` | Nullable base URL default. Unknown or account-specific URLs remain null; full URL validation applies when configuring a connection. |
| `headers` | `jsonb` | Required object, default `{}`; public non-secret header defaults only. |

## provider_model_templates

| Column | PostgreSQL type | Contract |
| --- | --- | --- |
| `provider_template_id` | `text` | Required parent reference and first primary-key column. |
| `id` | `text` | Required nonblank catalog model key; second primary-key column. |
| `name` | `text` | Required nonblank upstream model name. |
| `description` | `text` | Optional model description. |
| `protocols` | `jsonb` | Required array of supported text operations; default `[]`. |
| `paths` | `jsonb` | Required object mapping operation names to endpoint paths; default `{}`. Missing paths use operation defaults when preparing a draft. |
| `capabilities` | `jsonb` | Required declared capability array; default `[]`. |
| `max_context_tokens` | `bigint` | Optional positive value, at most 4,294,967,295. |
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
