# Database schema: provider templates

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Provider templates

The global catalog has no organization/user ownership or credentials. Templates describe
editable defaults and applicable configuration requirements; configured resources remain
independent. See [provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates)
for source matching, billing rules, and implementation boundaries.

## provider_templates

| Column | Type | Contract |
| --- | --- | --- |
| `id` | text | Stable nonblank primary key. |
| `name`, `description` | varchar(120), nullable text | Display name and optional description. |
| `logo_path` | text | Root-relative downloaded artwork path. |
| `protocol` | text | Provider-family hint; models declare operations. |
| `base_url` | nullable varchar(512) | Required safe HTTP(S) URL for a fixed endpoint. |
| `headers` | jsonb object | Non-secret public header defaults. |
| `authentication` | jsonb object | Keys are `api_key`, `oauth`, `none`, or `custom`. Exactly one configuration per method. `configured` declarations satisfy their flow/placement requirements; `unknown` requires a reason. |
| `endpoint_mode` | catalog_endpoint_mode | `fixed`, `account_specific`, `discovered`, `unknown`. |
| `endpoint_config` | jsonb object | Required account inputs, observed discovery source, or unknown reason. |
| `readiness` | generated catalog_readiness | Derived provider requirements; cannot be manually assigned. |
| `source_refs`, `model_info_sources` | jsonb arrays | Provenance and constrained retrieval/reference records. |
| `field_metadata` | jsonb object | Additional evidence, conditional values, and explanations. |

API-key placements contain operations, header/query location, name, prefix, and required adapter
hooks. OAuth declares authorization-code, device-code, or client-credentials flow, token endpoint,
applicable authorization endpoint, scopes, and required client inputs. Custom methods require a
named adapter and inputs. None of these records contains credential values. Unestablished flows
remain unknown. Account endpoints take typed required inputs; discovery requires observed
`base_url` field mapping. URL validation rejects embedded credentials and credential query parameters.

## provider_model_templates

| Column | Type | Contract |
| --- | --- | --- |
| `provider_template_id`, `id` | text | Composite primary key; parent FK cascades on deletion. |
| `upstream_model_id` | text | Exact printable ASCII request identifier, 1–512 characters without spaces. |
| `display_name`, `description` | nullable text | Optional presentation values. |
| `operations` | jsonb object | Supported text operations mapped to safe paths of at most 40 characters. |
| `capabilities` | jsonb object | Known capability names mapped to true/false/null. Absent or null is unknown. |
| `max_context_tokens`, `max_input_tokens`, `max_output_tokens` | nullable bigint | Distinct positive limits up to 4,294,967,295. Input caps never imply context. |
| `effort_mapping` | jsonb object | Optional low/medium/high/xhigh/max request values, 1–25 accepted characters. |
| `service_kind` | catalog_service_kind | `text`, `embedding`, `image`, `audio`, `video`, `rerank`, `unknown`. |
| `billing_model` | catalog_billing_model | `metered`, `subscription`, `subscription_with_overage`, `free`, `unknown`. |
| `billing_unit` | nullable catalog_billing_unit | `tokens`, `requests`, `images`, `seconds`, `characters`, `credits`, `videos`, `utf8_bytes`. Null for non-metered subscription/free billing. |
| `pricing_mode` | catalog_pricing_mode | `fixed`, `tiered`, `api`, `account_specific`, `not_applicable`, `unpublished`, `scheduled`, `unknown`. |
| `input_price`, `output_price`, `cached_price` | nullable numeric | Fixed USD/million token rates. No rounding typmod; finite, nonnegative, below 10^12, at most 18 decimal places and 28 total digits. |
| `pricing_config` | jsonb object | Currency/quantity, tiers, unit rates, credit conversion, subscription requirements, and cache/free evidence. |
| `cache_billing` | catalog_cache_billing | `separate_rate`, `standard_input_rate`, `unsupported`, `included`, `not_applicable`, `per_route`, `unknown`. |
| `specification_mode` | catalog_specification_mode | `stored`, `api`, `account_specific`, `not_applicable`, `unknown`. |
| `resolution_plan` | jsonb object | Each field selects an observed API source index or typed account inputs. |
| `unresolved_fields` | jsonb object | Required unknown/unsupported/unpublished requirements with nonblank reasons. |
| `readiness` | generated catalog_readiness | Derived model requirements, independent of its parent's requirements. |
| `source_refs`, `model_info_sources`, `field_metadata` | jsonb | Evidence and retrieval metadata, separate from applicable-value requirements. |

## Conditional contracts

Immutable CHECK functions validate closed keys, nested shapes, allowed values, and cross-column
requirements. Fixed token billing requires USD, quantity 1,000,000, and input/output rates.
Separate cache billing requires its rate; standard-input/unsupported cache behavior has no
separate rate and needs a source index and explanation. Subscription prices are null; complete
stored plans require fee, currency, period, positive quota, unit, and overage policy, while
account plans declare required inputs. Subscription-with-overage also requires metered pricing.
Free billing requires a source index covering prices, explanation, and explicit restrictions.

Token tiers contain `from_tokens`, nullable `to_tokens`, and rate strings. They start at zero,
are contiguous and nonoverlapping, and end unbounded. Scalar price columns remain null.
Unit rates contain amount, quantity, and conditions. Credit monetary conversion is explicit.
Unsupported conditional tariffs remain incomplete instead of becoming an assumed fixed rate.

API plans contain `method: api` and `source_index`. The referenced recipe must be observed,
select the exact upstream identifier, and map the target field with compatible units.
Account plans contain `method: account` and typed `required_inputs`. Price precision and billing
units still apply after acquisition; storing a recipe never validates a future response.

Per-route cache billing requires account-specific pricing and specifications. `route_options`
contain exact model ID, unique provider tag, provider identity, positive context, optional input/
output caps, explicit implicit-cache support, input/output/cache rates, context tiers, and a
verified endpoint source index. Options must match the retained endpoint record's identity,
context, cache support, and converted rates. A typed string input's `allowed_values` must equal
those route tags; the context resolution plan uses the same selection. Exact provider selection
and disabled fallbacks are mandatory. Scalar prices/context remain null until a route is chosen.
Malformed options, missing rates, duplicate tags, invalid source indices, and mismatched choices
are rejected. Endpoint arrays remain native source objects rather than arbitrary scalar mappings.

Scheduled token pricing requires `pricing_mode=scheduled`, USD per million tokens, and
`schedule { timezone: UTC, slots: [{ from_hour, to_hour, rates }] }`. Slots start at hour zero,
remain contiguous/nonoverlapping, and end at hour 24. Every interval has the applicable token
rates; scalar price columns remain null. Incomplete days, unsupported timezones, and invalid
rates are rejected. Context-token tiers and daily schedules are distinct policy types.

Fixed embedding/reranker token billing requires an input rate and no generated-token output
rate. Non-token rates retain their unit quantity; UTF-8-byte speech billing requires the
million-byte quantity. SiliconFlow's retained explicit KV-cache/lifecycle facts constrain cache
and selectable-operation claims. A declared exact output maximum cannot exceed its stored
context count. Website-rounded limits and contradictory source flags remain evidence or
unresolved requirements instead of being promoted to exact configuration.

## Retrieval and provenance

A source reference contains `kind` (`repository`/`web`), a nonempty string `reference`, revision/hash, fields, status
(`imported`/`estimate`/`verified`), and optional note. Imports preserve exact source identity;
references do not imply verification or account access.

`model_info_sources` contains 1–32 records with kind (`api`, `documentation`, `repository`,
`manual`), API URL or repository/documentation reference, access, evidence status, target fields, request/response mapping, pagination,
revision, and notes. API requests are GET-only with authentication type but no credential.
Observed responses have model-list/object format, JSON Pointer selection, explicit identity,
field pointers, and units. Page pagination is bounded to 1–1000 entries per page. Repository
sources require a revision. Manual sources contain no remote request.

Nested structure, closed keys, enums, access/auth consistency, pointer syntax, units, and paging
are constrained in PostgreSQL and decoded through Rust types. Uninspected credentialed schemas
remain references. Multi-provider catalogs requiring a second provider selector remain review
references until both identities can be expressed safely; array positions are not stable identities.

## Effective readiness and migration lifecycle

`provider_catalog_readiness` is a read-only join view keyed by provider/model identity. It
returns model readiness, provider readiness for the model's operations, and effective readiness.
Missing requirements dominate (`incomplete`), then named account/session inputs
(`needs_configuration`), then observed API acquisition (`needs_fetch`), otherwise `ready`.
Changing provider requirements immediately affects every related model in the view. API-key
placement must cover each declared operation; absent metadata and required adapter hooks block
readiness. Known model admission and catalog-presence limitations also remain blockers.

The restricted role receives SELECT only on both catalog tables and the view. No organization
resource references a template by FK. The correction migration locks and verifies reviewed
before/after snapshots and grants, executes offline, and refuses concurrent edits. Rollback drops
its view/functions/checks before restoring rows, original array capability shape, numeric typmods,
column names, and grants. No credentials or generic timestamps are added.

## Catalog research

`provider_template_research` has the provider ID as primary/foreign key, a JSONB `metadata`
object, and an `authentication_order` array. `provider_model_template_research` has a
composite provider/model primary/foreign key, JSONB `metadata`, and `operation_order`.
Both foreign keys cascade on template deletion. The metadata holds detailed `gemini_*`
and `openrouter_*` records. Previous list order supports a lossless migration rollback.
The restricted role has read access. Operational requirements and source-index evidence
remain on the template tables for database validation.

Core entities and named JSON structures decode these rows through PostgreSQL `TryFrom`
conversions. Invalid shapes produce safe API failures. Capability values preserve
true, false, and unknown null separately. Prices use decimal strings in serialization.
