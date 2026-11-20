# Provider configuration contract

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Providers](https://github.com/Midwess/compallm/wiki/Provider) → Provider configuration contract

Provider creation and persistence exist in Core/PostgreSQL. Catalog reads are exposed through providerTemplates, providerTemplate, and modelTemplate. Runtime provider management remains pending. Rust GraphQL input and catalog definitions under api/src/graphql supply Genql types and shared Rust-generated validation through the [application API](https://github.com/Midwess/compallm/wiki/API-reference). Registering the configured-provider input types exposes no write operations. Provider forms compose the generated contracts; no TypeScript API/validation snapshot remains.

## Scope and credentials

Configured providers belong to the verified active organization. Core services enforce applicable Cedar permissions and actual resource scope. Reads never return API keys, secret-header values, credential hashes, or reusable previews. A replacement credential is write-only; omission preserves the existing encrypted value. Cloning copies non-secret configuration and prices and requires a new credential.

Provider names are trimmed and case-preserved, nonblank, and at most 120 Unicode scalar values. Base URLs are absolute HTTP(S), at most 512 characters, and exclude whitespace, credentials, query, fragment, and backslash. Keys contain no whitespace and are at most 512 characters. Header names follow HTTP token syntax, are at most 128 characters, and are unique ignoring case. Server validation must not echo secrets.

Configured text models require names, operation-specific endpoint paths, positive context limits, explicit input/output/cache-read decimal prices, availability, and applicable capabilities/effort mappings. Upstream model identifiers use 1–512 printable ASCII characters without whitespace and are unique within the connection. Preserve vendor punctuation, including dots, slashes, and colons. Paths begin with `/` and retain the shared safe-path rules and 40-character bound. Effort values retain 1–25 ASCII letters, digits, hyphens, or underscores. Prices remain exact nonnegative strings below one trillion USD per million tokens, with at most 18 fractional places and 28 total digits. Zero is explicit free pricing; missing prices are never inferred. Context limits use the positive-u32 ContextTokens scalar, serialized as JSON numbers and mapped explicitly to TypeScript number; all values are exact in JavaScript. At least one submitted model is enabled.

## Relationships and writes

Persisted identities are strings preserving u64 precision. New models receive new identities; updates retain only authorized identities belonging to the target provider and organization. Omitted update fields preserve their values; explicit-null and collection replacement semantics must be defined in GraphQL before exposure. Relationship removal cannot silently delete logical models or usage history.

Creation accepts a nonempty batch for one organization, validates it before writes, and commits the entire batch atomically. Core creation methods require `&MemberPermission`, reject a different organization, and check `provider.create`. After generating the new parent identity, they check `provider.model.create` against that provider before any persistence. A missing grant or forbid rejects the whole batch, including for direct Core callers. It performs no upstream inference requests and never requires a prior successful connection test. Concrete clients perform optional tests outside transactions; probe, billing, admission, and cancellation rules remain unresolved.

Catalog discovery reads global provider/model templates without organization ownership, credentials, upstream calls, or enabling models. Summaries do not require loading model rows. Provider detail exposes its complete eligible model collection; model detail uses the provider/model identity pair. Provider/model templates use grouped configuration fields and linked research records. Lists and detail lookups use their complete configuration entity, with response fields determined by the frontend GraphQL selection. Provenance and research records remain database-only for human review; template queries neither select nor deserialize them. Catalog prices/limits may be unknown. Catalog provenance does not establish a foreign-key relationship to configured models.

Request adapters must produce complete Core entities, protect credentials before persistence, and map safe output projections. Keep SeaORM conversions and queries in PostgreSQL. Rust/Validify owns canonical input rules; generation preserves them in shared browser contracts. State-dependent authority, identity checks, and conflicts remain server work.

Key provisioning/rotation, secret headers, model translation, runtime read/update/delete services, and numerical request/collection limits remain unresolved. See [provider management](https://github.com/Midwess/compallm/wiki/Provider-management) and [templates](https://github.com/Midwess/compallm/wiki/Provider-templates).

Catalog billing and acquisition requirements now distinguish subscriptions, metered rates,
cache support, tiers, and account/API requirements. The current configured text-model input
still requires fixed input/output/cache rates; those alternative catalog forms need runtime
creation integration before they can be submitted. Catalog readiness is metadata readiness,
not a configured credential or an upstream connection test.
