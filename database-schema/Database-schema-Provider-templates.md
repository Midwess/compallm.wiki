# Database schema: provider templates

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Database schema](https://github.com/Midwess/compallm/wiki/Database-schema) → Provider templates

The global catalog has no organization/user ownership or credentials. Templates describe
editable defaults and applicable configuration requirements; configured resources remain
independent. See [provider templates](https://github.com/Midwess/compallm/wiki/Provider-templates)
for source matching, billing rules, and implementation boundaries.

## provider_templates

| Column | Type | Contract |
| --- | --- | --- |
| `id` | text | Catalog primary key and deferred foreign key to its research record. |
| `name`, `description`, `logo_path` | text | Provider display metadata. |
| `connection` | jsonb object | Protocol-family hint, optional base URL, supported authentication defaults, endpoint mode and named inputs. |
| `headers` | jsonb object | Public header defaults. |
| `readiness` | generated catalog_readiness | Available configuration requirements. |

## provider_model_templates

| Column | Type | Contract |
| --- | --- | --- |
| `provider_template_id`, `id` | text | Composite key, parent provider relationship, and deferred research relationship. |
| `upstream_model_id`, `display_name`, `description` | text | Exact request identifier and presentation metadata. |
| `service_kind` | catalog_service_kind | Model service category. |
| `connection` | jsonb object | Supported text operations and endpoint paths. |
| `headers` | jsonb object | Public model-header defaults. |
| `capabilities` | jsonb object | Supported, unsupported, or unknown declarations. |
| `limits` | jsonb object | Nullable positive context, input, and output token limits. |
| `thinking` | jsonb object | Effort mappings. |
| `pricing` | jsonb object | Billing model/unit, pricing mode, cache billing, exact scalar rates, and operational tariff configuration. |
| `readiness` | generated catalog_readiness | Completeness of available configuration defaults. |

## Linked research records

Provider research stores `metadata`, `source_refs`, `field_metadata`, `model_info_sources`,
retained endpoint/authentication evidence, original authentication order, and research `state`.
Model research stores the matching model identity, those sources/observations/recipes,
pricing evidence, specification acquisition mode, resolution plans, unresolved requirements,
original operation order, and research `state`.

Research state is `in_progress` or `complete`. Template configuration readiness remains
separate. Effective readiness views combine configuration with applicable unresolved
research and provider requirements. Queries return configuration data selected by clients.

The one-to-one links are required and deferred within a transaction. Research has a cascading
foreign key to its template, and the template references its research identity. Deferred
constraint triggers validate the joined records after configuration or research updates.
The legacy document views reconstruct validation inputs inside PostgreSQL. Application
queries avoid selecting or deserializing those documents.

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
