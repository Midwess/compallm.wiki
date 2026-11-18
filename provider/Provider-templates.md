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
Core entity, repository trait, or domain service. Planned read-only GraphQL handlers
query a concrete PostgreSQL repository directly and map database entities to
generated catalog response contracts. SeaORM queries remain in PostgreSQL.

Schema, immutable seeds, and a reversible catalog correction migration are implemented.
Runtime catalog queries and frontend discovery remain planned. The correction migration
embeds reviewed provider/model rows, applies without network access, and grants the restricted
database role SELECT on the global catalog tables. It verifies the expected catalog and
privilege state before changes and refuses to overwrite edits when applying or rolling back.

9Router is the initial catalog source, pinned to a commit. Exact provider/model matches from
a pinned models.dev checkout supplement limits, prices, descriptions, and capabilities.
Pinned LiteLLM metadata supplements exact provider/model matches and records source conflicts
without overwriting higher-priority defaults. Provider aliases and transport families are
normalized before comparison. Candidate providers require brand, endpoint, and adapter review
before insertion; LiteLLM gateway endpoint support does not establish native vendor support.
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

[LiteLLM's model website](https://models.litellm.ai/) reads its public price file and supplements
metadata from models.dev. Exact Cohere chat-adapter matches supply separate input caps;
NVIDIA entries supply explicit output limits and capability flags. Input caps remain separate
from context. Higher-priority provider defaults are retained when catalogs disagree.

[Artificial Analysis](https://artificialanalysis.ai/models) publishes model and provider-host
datasets through its public page loader. Provider-host prices, median model prices, rounded
context displays, and quantization variants have different meanings. The reviewed incomplete
SiliconFlow/Cohere matches still have null cache prices; their records are source evidence
without complete fixed defaults. `three-catalog-investigation.json` records source hashes,
filled fields, retained conflicts, and rejected product/region matches.

`resolution-ledger.json` records every remaining model/field pair and its reviewed sources.
The ledger reports incomplete numeric data even when a reason is known. Catalog validation
and source provenance do not establish account access, current upstream behavior, or completeness.

## How to retrieve model information

`model_info_sources` on provider and model templates describes the available retrieval methods.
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
contain 1–32 entries. Each missing numeric limit or token price must name a retrieval or
manual-completion method for that field. Empty arrays, malformed recipes, embedded URL credentials, credential query parameters, unknown properties,
and claims of an observed API without a response mapping are rejected. Source metadata never
stores API keys or reusable authorization headers. Retrieval methods do not execute themselves;
no refresh scheduler or runtime network fetcher is introduced by the catalog migration.

## Required resolution method

Each model template has an `info_resolution` PostgreSQL enum. This selects the method for
completing the text configuration; `model_info_sources` can also retain optional refresh
sources and research references.

| Method | Enforced requirement |
| --- | --- |
| `predefined` | Supported text operations with paths, declared capabilities, positive context size, and all three exact token rates are stored. `model_info_url` and unresolved reason are null. |
| `api` | `model_info_url` matches observed API mappings for context and all three rates, with exact model identity and compatible units. Operations, paths, and capabilities are stored. |
| `hybrid` | Stored configuration plus observed API mappings at `model_info_url` cover one to three missing scalar requirements. |
| `unresolved` | A nonblank `info_resolution_reason` explains the blocker; `model_info_url` is null. This is not a completed text configuration. |

Descriptions, separate input/output caps, and unsupported optional effort settings need not
be populated to complete the text configuration. Non-text services and unsupported transports
remain unresolved for this flow. A source record naming a field does not satisfy API coverage:
credential challenges and uninspected schemas remain references. Known incompatible precision,
variable/subscription/credit billing, non-applicability, or lifecycle blockers prevent an API
mapping from declaring that field resolved. API execution must still validate returned values;
these constraints validate a declared plan, not a future response or account access.

The backfill selects stored defaults for 833 models. Another 448 declared text models and
1,044 other catalog rows remain unresolved. No current incomplete row has a verified API plan
that supplies all missing representable defaults. Optional API sources remain recorded on
complete rows without making a network request mandatory. No runtime fetcher is implemented.

Pinned upstream behavior does not establish universal metadata completeness. 9Router can use
a generic context default and return null from pricing lookup. LiteLLM tries dynamic metadata
and static catalog/name matching, can report an unmapped model, and can substitute zero for
unset costs. Compallm does not promote those fallback values into exact defaults.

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

`logo_path` stores a root-relative path such as `/assets/providers/openai.svg`.
Artwork is downloaded to `portal/public/assets/providers`, served from the application origin,
and available in Storybook previews. The manifest records source URLs, revisions, attribution,
and checksums. Brand aliases may share artwork; local services use identified service artwork.
Protocol family is a catalog hint and does not select the operation of every model.

Model defaults include the exact `upstream_model_id`, optional `display_name`, description, supported text operations,
per-operation endpoint paths, capabilities, optional context/input/output limits, effort-name
mappings, and three optional exact token prices. A model may declare several
operations or none when it cannot be selected in the text-creation flow.
Input, output, and context limits remain distinct. An imported maximum input value never
substitutes for an unknown context window. Missing context and prices remain unknown. Explicit zero is a free price; no
missing price becomes zero. Prices are `numeric(20,8)` and nonnegative, matching
the existing price precision. Catalog names retain upstream punctuation and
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

JSONB fields retain typed object/array shapes and empty defaults. They are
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

Planned catalog queries list provider template summaries without model rows and retrieve one selected template with its model templates. Both read
from the same global tables; request organization does not filter their data.
Authentication policy at the API boundary remains separate from data ownership.
Resolve operation authorization before runtime integration.

The model table references its provider template with cascade deletion. No
organization-owned provider or model has a foreign key to templates, so removing
a template cannot remove a configured connection, model, binding, or usage record.
Catalog references are provenance only. No template write API is introduced.

See [table definitions](https://github.com/Midwess/compallm/wiki/Database-schema-Provider-templates)
and the [API contract](https://github.com/Midwess/compallm/wiki/Provider-contract).
