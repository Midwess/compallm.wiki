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
SeaORM entities live only in the PostgreSQL crate. Core provider-template entities represent configuration defaults and catalog requirements independently of PostgreSQL. The concrete PostgreSQL catalog repository converts SeaORM rows into these entities and decodes application configuration JSONB through serializable Rust structures. GraphQL handlers query that repository through native dependency projections. SeaORM queries remain in PostgreSQL.

Schema, immutable seeds, and a reversible catalog correction migration are implemented.
Catalog GraphQL reads are implemented. Portal catalog discovery remains planned. The correction migration
embeds reviewed provider/model rows, applies without network access, and grants the restricted
database role SELECT on the global catalog tables. It verifies the expected catalog and
privilege state before changes and refuses to overwrite edits when applying or rolling back.

opensource(9) is the initial catalog source, pinned to a commit. Exact provider/model matches from
a pinned models.dev checkout supplement limits, prices, descriptions, and capabilities.
Pinned opensource(l) metadata supplements exact provider/model matches and records source conflicts
without overwriting higher-priority defaults. Provider aliases and transport families are
normalized before comparison. Candidate providers require brand, endpoint, and adapter review
before insertion; opensource(l) gateway endpoint support does not establish native vendor support.
Official provider documentation and OpenRouter's public model catalog supply verified
corrections. Each source reference records its exact URL, revision when applicable, fields,
and status: `imported`, `estimate`, or `verified`. A source note records relevant pricing
conditions. Imported metadata is not automatically verified and remains editable configuration.
Provider aliases are matched to the same product and region. For example, Alibaba Coding Plan,
Alibaba Model Studio, and Alibaba Token Plan do not share one interchangeable price record.
Official public model catalogs and individual model-detail endpoints supplement repository data;
research handles pagination and checks exact IDs or vendor-published aliases.
Public website model records supplement authenticated APIs when the same provider publishes
those records without credentials.
Venice's `type=all` catalog supplies non-text service descriptions, capabilities, embedding
input limits/dimensions, and native per-image rates. Those units never become text-token prices.
Public model-info booleans update capabilities explicitly; a missing flag does not establish
lack of support. Input/output limits and effort values are copied only when actually published. Billing-ratio APIs require the provider's actual unit and
conversion rule; a ratio is never imported as a dollar price. OpenRouter endpoint records
preserve provider-dependent prices and distinguish an unpublished tariff from no listed endpoint.

LLM Gateway's [public catalog API](https://api.llmgateway.io/v1/models) supplies
provider-scoped metadata for exact model matches. Provider selection includes the product,
region, and upstream identifier: its Alibaba default is Singapore, while its Baidu adapter
uses an international API distinct from the China Qianfan template. Standard Zai/Moonshot
API prices do not describe GLM/Kimi coding plans. Missing gateway price fields serialize as
zero, so zero alone cannot establish free cache billing. Context-tier prices retain their
conditions. Deactivated mappings remain research references.

[opensource(l)'s model website](https://models.litellm.ai/) reads its public price file and supplements
metadata from models.dev. Exact Cohere chat-adapter matches supply separate input caps;
NVIDIA entries supply explicit output limits and capability flags. Input caps remain separate
from context. Higher-priority provider defaults are retained when catalogs disagree.

[Artificial Analysis](https://artificialanalysis.ai/models) publishes model and provider-host
datasets through its public page loader. Provider-host prices, median model prices, rounded
context displays, and quantization variants have different meanings. The reviewed incomplete
SiliconFlow/Cohere matches still have null cache prices; their records are source evidence
without complete fixed defaults. `three-catalog-investigation.json` records source hashes,
filled fields, retained conflicts, and rejected product/region matches.

OpenRouter exact model identifiers and canonical detail links are distinct. A `:free` or
`:batch` model's `links.details` may point to paid base-model endpoints. Endpoint defaults
require the response identity to match the requested model ID. Four new synchronous text
IDs are included; batch-only entries are not mapped to synchronous operations.

Exact free variants with explicit zero input/output tariffs use `billing_model=free`, with
account rate limits and optional paid features recorded separately. An absent cache tariff
is not zero. `supports_implicit_caching=false` means automatic caching is unsupported;
explicit caching may still have a published rate. The catalog preserves both facts.

For route-dependent tariffs, `cache_billing=per_route` and account-specific pricing require
selection from fully priced `route_options`. Allowed input values equal the stored route tags;
context, token rates, tiers, provider identity, and source evidence remain attached to each
option. A route policy requires exact provider selection and disabled fallbacks. No route is
selected or request executed by the catalog migration. Empty exact-ID endpoint responses and
identifiers absent from the current model list retain explicit availability blockers.
`openrouter-enrichment.json` records source responses, hashes, changes, and rejected aliases.

SiliconFlow's complete public pricing collection contains 147 CMS records representing
144 unique API identifiers. The pricing page's Load More components paginate in groups of
five; the reviewed collection includes every record, including deprecated entries and media
services. Exact `api_model_name` and `api_endpoint` bind the records to the global API host.
Three duplicate CMS records collapse by exact request ID, preferring a current record while
retaining duplicate/status evidence. `siliconflow-enrichment.json` records the full ID inventory,
field bindings, dataset checksum, and decoded-byte coverage.

An explicit `kv_cache=false` establishes unsupported KV-cache billing, while a blank tariff
alone does not. Published input/output/cache rates, false/true service flags, request controls,
exact output maxima, model architecture, license, and native billing units remain distinct.
Model-card context integers are retained with exact quotes only when they agree with the
provider's deployment label. Rounded K labels are preserved without numeric expansion;
contradictory rounded defaults are removed. The generic website reasoning flag conflicts
with reasoning controls on some models; model-specific controls supply positive evidence and
the conflict remains recorded. Invalid `nan` pricing is never imported as a number.

Per-image and per-video charges retain their units; speech uses USD per million UTF-8 bytes,
which cannot be converted to character or token prices. Embedding/reranker token pricing needs
an input rate without a fabricated output rate. Two DeepSeek tariffs use contiguous UTC
peak/off-peak schedules covering all 24 hours; scalar prices remain null. MiniMax-M3's `512k`
context-price boundary remains a named requirement until the exact token threshold is known.
SiliconFlow has 43 ready and 13 incomplete selectable text entries; deprecated and non-text
identities are retained without selectable text operations.

User-supplied Gemini research remains labeled suggestion metadata. Source-linked NVIDIA
model cards and API references are checked separately: a request schema's default is not
its maximum, and input-only context differs from total context. PaliGemma's documented
output maximum is 1,024, while its model-card context is 8,192; its standalone VLM host/path
is outside the standard integrate.api.nvidia.com chat configuration. Nemotron Content Safety
publishes 131,072 context tokens and a 4,096 hosted output maximum. Bolt and MiniMax-M3.1-Flash
publish 65,536 hosted output maxima. Source URLs and schema excerpts remain attached.

NVIDIA's Developer Program FAQ establishes free hosted prototyping access. For the nine
reviewed exact IDs also observed in its public hosted-model list, billing is free with the
program/use restrictions recorded. Included token charges do not establish caching support.
Self-hosted production licensing, partner tariffs, initial credit quantities, fixed RPM claims,
and credit-system removal timing remain separate; unverified Gemini claims do not become
account entitlements or universal billing facts. `nim-gemini-revision.json` distinguishes
suggestions from the independently sourced changes.

`resolution-ledger.json` records every remaining model/field pair and its reviewed sources.
The ledger reports incomplete numeric data even when a reason is known. Catalog validation
and source provenance do not establish account access, current upstream behavior, or completeness.

## How to retrieve model information

`model_info_sources` on the linked provider and model research records describes the available retrieval methods.
It is separate from `source_refs` (where stored values came from) and `field_metadata` (why a
value is missing or conditional). Compallm owns this contract. External catalogs contribute
information and observed response shapes without imposing their application architecture.

Each source has a kind, access requirement, evidence status, relevant fields, revision, and
notes. API sources record GET, credential type, a JSON response selector, field pointers and
units, and observed pagination. A model recipe selects its exact provider-scoped identity.
Provider recipes describe catalog discovery without choosing one model. An endpoint challenge
or a reference URL never establishes field coverage. An absent model can retain a documented
list lookup for identity discovery without claiming that the API currently returns its limits.

Observed public APIs have a known response mapping. Credential-required references can have
no response mapping until authenticated inspection. Documentation and pinned repositories
remain references requiring review, and manual sources explain missing or account-specific
configuration. A model may use several methods, such as an API for limits and a pricing page
for cache rates. Source-native objects require provider-specific interpretation; price units
stay explicit, and route-dependent structures do not become one universal scalar.

PostgreSQL and typed Rust decoding constrain source kinds, GET methods, access/authentication
consistency, JSON pointers, units, field coverage, and model-list pagination. Source arrays
contain 1–32 entries. Missing applicable requirements name a validated acquisition plan or an explicit unresolved
reason. Optional and inapplicable numeric fields may remain null. Empty arrays, malformed recipes, embedded URL credentials, credential query parameters, unknown properties,
and claims of an observed API without a response mapping are rejected. Source metadata never
stores API keys or reusable authorization headers. Retrieval methods do not execute themselves;
no refresh scheduler or runtime network fetcher is introduced by the catalog migration.

## Applicable requirements and readiness

Authentication, billing, cache behavior, and information acquisition are independent. OAuth
can authenticate a paid API; an API key can authenticate a subscription. Provider templates
store authentication and endpoint defaults in their `connection` object.
Each supported authentication method declares a complete flow/placement or an explicit unknown
reason. Fixed endpoints require a safe HTTP URL. Account-specific endpoints require named,
typed inputs. No credentials are stored in the catalog.

Model templates declare `service_kind`, `billing_model`, `billing_unit`, `pricing_mode`,
`pricing_config`, `cache_billing`, `specification_mode`, `resolution_plan`, and
`unresolved_fields`. PostgreSQL enums and cross-column checks enforce the combination.
Capabilities are a map: true means supported, false means unsupported, and null or absence
means unknown. Optional capability declarations, descriptions, separate caps, and effort
settings remain unknown when the sources do not establish them.

| Requirement | Enforced behavior |
| --- | --- |
| Fixed metered token billing | USD per million input/output rates are required; cache billing is checked independently. |
| Separate cache rate | An exact cache rate is required for fixed pricing and in each applicable tier. |
| Standard input cache rate | Cache rate is null; input pricing applies. A source reference and explanation establish the rule. |
| Per-route cache billing | Fully priced endpoint choices and named route selection are required; scalar rates remain null. |
| Unsupported caching | Cache rate is null; source evidence establishes unsupported billing. This does not mean free caching. |
| Subscription | Token prices/unit are null. Product, plan, fee, quota, reset period, and overage policy are stored, or named account inputs remain required. |
| Subscription with overage | Subscription entitlement and applicable metered overage pricing are required. |
| Free | A source reference, explanation, and restrictions are required; absent prices do not establish free usage. |
| Tiered pricing | Complete token intervals start at zero, remain contiguous, and end unbounded. Every applicable rate is present. Scalar prices stay null. |
| Scheduled pricing | Explicit UTC intervals cover the full day without overlaps or gaps; every interval has applicable rates. |
| Other billing units | Amount, quantity, currency, and conditions remain explicit. Credits need an explicit USD conversion for fixed monetary pricing. |
| API acquisition | Each target field names an observed source, exact model identity, field pointer, and compatible unit. Reference URLs and uninspected schemas cannot satisfy it. |
| Unknown/unpublished | A named unresolved requirement and reason remain mandatory; the row cannot become ready. |

`readiness` is generated on each table. Applications must use the read-only
`provider_catalog_readiness` view for a model's effective state: it combines provider and
model requirements, operation-specific auth placement, and required session headers.
Provider edits change the view immediately without stale copied flags.

| State | Meaning |
| --- | --- |
| `ready` | All applicable requirements for the currently supported text configuration are populated. |
| `needs_fetch` | Required values have complete observed API recipes but still need retrieval and validation. |
| `needs_configuration` | Required account, endpoint, session, or subscription inputs remain. |
| `incomplete` | A required fact, acquisition method, supported transport, or admission requirement is unresolved. |

Incomplete requirements take precedence, followed by configuration and fetch requirements.
Known client restrictions and an exact identifier missing from the inspected current catalog
remain blockers. Required adapter hooks are not treated as implemented. Non-text execution
contracts remain outside the supported creation flow, even where media facts are available.

The current 1,286 selectable text entries have 787 effective ready states, 64 requiring
configuration, and 435 incomplete states. Across all 2,416 catalog models, the view reports
787 ready, 64 requiring configuration, and 1,565 incomplete. These counts include provider
requirements; model-only completeness is not the effective result. Four exact published
prices previously blocked by decimal precision are restored. Billing classification retains
70 subscription records without invented token rates.

Catalog readiness describes template requirements. It does not establish credentials, account
access, upstream availability, optional metadata completeness, or a working runtime integration.
The current model-create contract still accepts complete fixed token prices; subscription,
tiered, and cache-unsupported catalog states require future form/API integration. Neither a
refresh scheduler nor a network fetcher is introduced by this migration.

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

Provider defaults include display name, description, logo path, protocol family,
nullable base URL, and non-secret headers. Missing, account-specific, or
non-HTTP endpoints remain null until configured. The original seed has ten such
providers, including Azure, AWS Bedrock, and Cloudflare account-specific routes.

The fresh database catalog seed copies each provider's YAML `logoUrl` into
`catalog_providers.logo_url` and exposes it to Portal as `logoUrl`. Bundled artwork
lives in `portal/static/assets/providers` and is available in Storybook previews.
The browser resolves `/assets/providers/openai.svg` against the Portal origin and
uses absolute HTTP(S) URLs as written. Portal does not proxy remote logos. The
bundled catalog uses local paths only and assigns a generic icon when provider
artwork is unavailable. The artwork manifest records source URLs, revisions,
attribution, and checksums. Providers under the same brand may share artwork.
Protocol family is a catalog hint and does not select the operation of every model.

Model defaults include the exact `upstream_model_id`, optional `display_name`, description, supported text operations,
per-operation endpoint paths, capabilities, optional context/input/output limits, effort-name
mappings, and three optional exact token prices. A model may declare several
operations or none when it cannot be selected in the text-creation flow.
Input, output, and context limits remain distinct. An imported maximum input value never
substitutes for an unknown context window. Missing context and prices remain unknown. Explicit zero is a free price; no
missing price becomes zero. Prices use unconstrained PostgreSQL `numeric` with explicit finite/nonnegative bounds: fewer
than one trillion USD per million tokens, at most 18 decimal places, and at most 28 total digits.
Rust and generated browser validation enforce the same bounds. Published values are never rounded on insert. Catalog names retain upstream punctuation and
lengths; configured upstream identifiers accept 1–512 printable ASCII characters without whitespace.
Catalog identity, request identifiers, and display labels remain distinct.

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

JSONB fields retain constrained object/array shapes. They are
configuration defaults, not arbitrary upstream payload dumps. All header values
are public non-secret defaults. Templates contain no API key, credentials,
organization/user ownership, availability state, or generic timestamps.

## Configuration requirements

Provider authentication metadata lists supported methods and operation-specific header placement
and prefixes without credentials. Required adapter hooks remain explicit requirements; a matching
wire format alone does not implement them. Endpoint requirements distinguish fixed URLs,
account-specific URLs, and unresolved endpoints. Model operations determine compatibility;
provider family is a hint. Gemini can supply its documented OpenAI-compatible endpoint.

Deprecated or legacy entries requiring lifecycle review retain catalog identity without selectable
text operations. Setting-only duplicates are consolidated where the upstream identifier is shared.
`field_metadata` explains unavailable or conditional values. `unknown` means no exact default
has been recorded; `account_specific` requires deployment/account configuration;
`subscription_based` cannot be represented as a universal USD/token rate; `variable` identifies
dynamic routing prices; and `unsupported_precision` retains the published decimal for review.
`standard_input_rate` records a documented rule that input receives no separate cache discount,
and `conditional` retains applicable pricing multipliers. `requires_authentication` identifies
an official catalog that returned HTTP 401, and `unconfigured` distinguishes absent effort
mappings from a claim that reasoning is unsupported. `not_applicable` identifies exact
embedding/media source entries that use a different output or billing unit. `unpublished`
records an inspected official source without a numeric tariff; `no_public_endpoint` identifies
a model without listed serving endpoints. `migration_required` records a documented service
transition; `credit_based` distinguishes account credits from fixed token prices; and `deprecated`
records an explicit provider retirement notice. These classifications do not replace
source references or make unavailable values valid configured inputs.

Coding-plan quotas and subscription-included zero values never imply universally free tokens.
Featherless model pages publish discounted cache rates that its public API can omit. Inspect
the exact model page before applying a standard-input fallback; API omission alone proves no price. BazaarLink's documented API host is `https://api.bazaarlink.ai/v1`.

Missing prices and context remain unknown. Published pricing can vary by tier, region, or time;
for example, DeepSeek source notes identify peak defaults and off-peak conditions. A valid draft
is not a guarantee of current availability, correct account pricing, or working credentials.

Run `node scripts/verify-provider-catalog.mjs` after building the shared contract to inspect logo
coverage, source structure, selectable identity uniqueness, operation paths, and generated
configuration compatibility. Missing defaults are reported explicitly rather than replaced.

## Gateway requirements

OpenCode's model API lists native formats, while its harness documentation defines translation
for paid and Go text models through Chat Completions, Responses, and Messages. Their provider
bases are `https://opencode.ai/inference` and `https://opencode.ai/inference/go`; protocol paths
retain `/openai/v1` or `/anthropic/v1`. Go requires a stable `x-opencode-session` header, supplied
per conversation rather than stored as one static template value. Free-tier pay-as-you-go chat
models are restricted to OpenCode clients, and a Console API key alone does not remove this limit.
Model defaults retain these access conditions. Catalog completeness does not establish admission.


## Reads and relationship

The flat GraphQL queries are `providerTemplates`, `providerTemplate(id)`, and
`modelTemplate(providerTemplateId, id)`. Verified organization membership is required.
Catalog rows remain global. Provider search uses the shared filter and ordering inputs,
including case-insensitive partial matching with `name: { ilike: "%name%" }`.
The default page has 20 providers and the repository caps pages at 100. Cursor bindings
include the verified member, filters, and ordering.

`ProviderTemplate.models` returns a complete collection without pagination arguments.
Its pageInfo has false next/previous flags. Model identity remains the provider/model
pair. Results include only models with effective API-key readiness and defaults accepted
by the current text-model configuration contract. Missing or ineligible model lookups
return null. Providers remain visible when their eligible collection is empty.

Provider and model queries load their configuration entities normally. GraphQL returns the fields selected by the Portal query.
Query projections omit provenance, field research, pricing evidence, acquisition plans, and model-info recipes. These records support human database review and are absent from GraphQL output.
Reads use the request database authority and perform no upstream calls or writes.

The model table references its provider template with cascade deletion. No
organization-owned provider or model has a foreign key to templates, so removing
a template cannot remove a configured connection, model, binding, or usage record.
Catalog references are provenance only. No template write API is introduced.

See [table definitions](https://github.com/Midwess/compallm/wiki/Database-schema-Provider-templates)
and the [API contract](https://github.com/Midwess/compallm/wiki/Provider-contract).

## Template configuration and research

Provider templates group connection defaults and public headers. Model templates group
connection operations, headers, capabilities, limits, thinking, and pricing, following
the configured-provider/model organization. Unknown defaults remain nullable. Model lists
and detail queries use the same Rust entity, and GraphQL returns selected fields.

Each template has a required one-to-one research record. Sources, observations,
acquisition recipes/plans, unresolved research requirements, pricing evidence, and
investigation notes live in `provider_template_research` or
`provider_model_template_research`. Templates and research share stable catalog IDs.
Deferred foreign keys allow creation in one transaction and prevent deleting research
while its template remains. Deleting a template cascades to its research record.

Research `state` tracks `in_progress` or `complete`. The migration initializes it from
whether applicable research requirements were resolved. Configuration `readiness` belongs
to the template and reflects available configuration defaults. Effective catalog eligibility
also considers unresolved research requirements and provider authentication through the
read-only readiness views. Those results are preserved by the migration.

Application queries decode only typed configuration structures. Review information stays
in PostgreSQL for human inspection. Linked-row constraint triggers check configuration
against research evidence when either record changes and reject inconsistent transactions.
Source indices, exact decimal values, estimates, and original list order remain preserved.

A new reversible migration moves the data and groups configuration fields. Earlier merged
migrations remain immutable. Rollback refuses model-header overrides that the previous
schema cannot represent.
