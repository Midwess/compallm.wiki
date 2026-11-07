# Provider API contract

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Providers](https://github.com/Midwess/compallm/wiki/Provider) → Provider API contract

## Scope and status

Decision: registry discovery and organization-scoped provider management use the
contracts below. Implementation is limited to Rust schemas, generated OpenAPI,
TypeScript clients/validators, and consumer type adapters. These operations are
not registered HTTP routes. Registry reads, HTTP authorization, persistence integration, and upstream calls
remain unimplemented. Global catalog tables are defined separately by the
[template schema](https://github.com/Midwess/compallm/wiki/Provider-templates); migration execution is separate.

Rust owns input rules and exports them through the [shared input contract](https://github.com/Midwess/compallm/wiki/Portal-validation).
Portal and Storybook consume the same generated package. UI drafts keep strings,
local row IDs, searches, and credentials in their existing scopes. Contract linkage
does not authorize network calls or simulate successful server operations.

All operations require a verified session and owner/administrator membership in
the current organization. Scope comes from the session, never a body organization
ID. Cookie writes follow the existing same-origin policy. JSON uses camelCase;
input objects reject unknown properties. Persisted IDs are positive decimal
strings, preserving precision in JavaScript. Registry IDs are separate opaque strings.

## Operations

| Method and path | Operation ID | Success |
| --- | --- | --- |
| `GET /api/provider-registry` | `listProviderRegistry` | `200`, `{ providers: [...] }` |
| `GET /api/provider-registry/{registryId}` | `getProviderRegistry` | `200`, `{ provider, models }` |
| `GET /api/providers` | `listProviders` | `200`, `{ providers: [...] }` |
| `GET /api/providers/{providerId}` | `getProvider` | `200`, provider detail |
| `POST /api/providers` | `createProviders` | `201`, `{ providers: [...] }` in request order |
| `PUT /api/providers/{providerId}` | `replaceProvider` | `200`, provider detail |
| `PATCH /api/providers/{providerId}` | `patchProvider` | `200`, provider detail |
| `DELETE /api/providers/{providerId}` | `deleteProvider` | `204`, no body |

Lists return the complete current collection; pagination and server filtering
are outside this initial contract. Registry list entries contain `id`, `name`,
`protocol`, and nullable `baseUrl` connection defaults. Null means that a fixed
endpoint is unavailable and must be supplied before creating a connection. `protocol` is a catalog family hint
(`openai_compatible`, `anthropic`, or `provider_specific`), not a provider-wide
request adapter. Registry detail adds model identities, supported text operations,
capability flags, descriptions, and optional context, effort, and price defaults.
Registry data is backed by global provider/model template tables without
organization or user ownership. Future registry handlers call a concrete
PostgreSQL repository directly; no Core service is needed. List queries exclude
models, and detail queries load the selected template’s model rows. Unknown prices are omitted, never represented as zero. Discovery does not enable
models, use credentials, or contact upstream inference services.

Saved-provider summaries contain `id`, `name`, and `baseUrl`. Detail adds configured
models and header names. Reads never return API keys, header values, credential
hashes, or credential-derived previews. Avatar upload remains a separate unresolved
contract and is not accepted by these requests.

## Creation and models

Creation accepts `{ providers: [definition, ...] }`. Each definition contains
`name`, `baseUrl`, `apiKey`, `headers`, and `models`. Names are trimmed, required,
and at most 120 Unicode scalar values; comparison preserves case. Base URLs are
absolute HTTP(S), at most 512 characters, with no whitespace, credentials, query,
fragment, or backslash. Keys are required, contain no whitespace, and have at most
512 characters. Header entries are `{ key, value }`, retaining submitted order.
Names follow HTTP token syntax, are at most 128 characters, and are unique ignoring
case. Values and Authorization syntax use the shared HTTP rules.

A model write contains `configuration` and, on updates, an optional persisted `id`.
Creation rejects model IDs. Configuration contains:

| Field | Contract |
| --- | --- |
| `name` | 1–40 ASCII letters, digits, underscores, or hyphens; unique within the connection. |
| `protocol` | `openai_chat_completions`, `openai_responses`, or `anthropic_messages`. |
| `path` | Required endpoint path, at most 40 characters, beginning with `/`; shared safe-path character rules apply. |
| `maxContextTokens` | Required integer from 1 to 4,294,967,295; new UI drafts start at 250,000. |
| `enabled` | Boolean, defaults to true. At least one configured model must be enabled. |
| `effortMapping` | Optional `low`, `medium`, `high`, `xhigh`, and `max` fields; each configured value uses model-name characters with a 25-character limit. Empty mappings use `{}`. |
| `capabilities` | Declared capability flags; defaults to `[]`. |
| `inputPrice`, `outputPrice`, `cachedPrice` | Required exact nonnegative decimal strings in USD per million tokens, below one trillion with at most eight fractional digits. Explicit zero is free. |
| `catalogRef` | Optional `{ provider, model }` registry identity; independent of edited names. |

Model detail contains a required persisted `id` and the same `configuration`.
Creating connections creates no logical models or router bindings. Append the
model path to the base URL while preserving its path prefix. Maximum output tokens,
media adapters, and arbitrary protocols are outside this text-model contract.
Registry model names may retain upstream punctuation; enabling or editing one
requires a valid configured model name and all explicit prices.

## Replacement, partial updates, and deletion

PUT requires `name`, `baseUrl`, `headers`, and `models`. PATCH accepts any nonempty
subset of those fields. Collections are replaced completely when supplied; omitted
PATCH fields remain unchanged. Empty header arrays remove all custom headers.
Model arrays must contain at least one enabled model and unique names and IDs.
An existing model ID preserves its identity while replacing its configuration;
no ID creates a model; omitted existing models are removed. IDs must belong to the
connection and organization. State-dependent ownership and removal checks remain
server work.

Both update methods accept an optional `apiKey`. Omission preserves the stored
credential; empty strings and null are invalid. Other optional update fields also
reject explicit null. For updates, each header contains `key` and optional `value`:
omitting a value preserves the stored value for that case-insensitive name.
New header names require a value. This allows clients to preserve secrets they
cannot read. Changing a header name requires its replacement value.

DELETE removes the connection, its configured provider models, and associated
router bindings within the organization. It does not delete logical models or
usage history. Exact repository retention and foreign-key behavior must be checked
before runtime deletion is implemented.

## Errors and implementation boundaries

Errors retain `{ "message": "..." }`. `400` covers malformed or unsupported
configuration; `401` requires authentication; `403` denies role/origin access;
`404` covers missing registry entries or organization-scoped providers; `409`
covers provider-name conflicts. Mutations are atomic, including the creation
batch. No response echoes secrets or raw upstream payloads. Detailed field-error
codes, parameters, and messages remain deferred.

Stateless field validators and contract exporters live in `compallm_utils::input`.
Core Validify implementations compose these helpers to enforce domain invariants.
The future management service owns
state-dependent authorization, conflicts, secret protection, and identity checks.
PostgreSQL owns persistence and concurrency guards. Credential processing and
reads precede short transactions grouping multiple writes. No transaction spans
an external call. PUT, PATCH, create, and delete perform no inference requests.

Connection testing remains separately planned in [provider management](https://github.com/Midwess/compallm/wiki/Provider-management).
Its probe, billing, cancellation, and admission rules are unresolved and no test
endpoint is added here. Translating text-model configuration to Core persistence,
registry sourcing/refresh, deployment key provisioning/rotation, request and
collection size limits,
and secret-header storage remain unresolved before runtime integration.

## Core integration boundary

Provider creation delegates to the entity-based
[Core creation contract](https://github.com/Midwess/compallm/wiki/Provider-management#core-creation-contract).
The API adapter must translate request fields into complete Core configuration,
authorize organization access, encrypt the API key with `ProviderApiKey::new`,
protect secret headers, and map safe responses that omit the encrypted field.
Internal reads retain ciphertext; plaintext is available only through the
credential's explicit `read(&cipher)` method. Core creation alone does not
register these HTTP operations or
resolve endpoint-path, effort-mapping, or secret-storage integration gaps.
