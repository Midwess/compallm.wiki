# Shared input validation

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Shared input validation

Rust owns input shapes, normalization, defaults, and validation. GraphQL inputs stay under `api/src/graphql` and are the sole source for generated validation contracts. There is no parallel `api/src/contract` DTO tree. Core retains domain invariants, and PostgreSQL owns state-dependent persistence and concurrency checks.

## Export and generation

Inputs derive Validify plus the project ExportValidation derive. ExportValidation uses Schemars for structural JSON Schema and reads the same Validify attributes for length/range constraints and normalization. It does not run validation. Resolvers still call `validify()` before Core execution. Unsupported validation/modifier attributes fail compilation instead of producing weaker rules.

Custom validators supply a sibling `<function>_contract()` with portable metadata. Browser runtime helpers explicitly implement named formats and collection rules; unknown formats/rules fail generation. Export Rust email-parser character classes and UTF-8 limits from the dependency, rather than guessing a JavaScript regex. Preserve Rust Unicode trim, ASCII-only lowercase, scalar-value length, exact decimal strings and u64 resource-ID strings. Modification order is restricted to supported trim-then-lowercase semantics. Optional provider form fields preserve omission and reject explicit null. Juniper input defaults and enum spelling must agree with the exported GraphQL input metadata. During SDL export, normalize Juniper string-encoded enum defaults to enum literals using their Rust-exported field types before compatibility checking; do not invent or override default values.

`cargo run -p compallm-api -- generate` exports the live Juniper SDL and validation JSON Schema, invokes the local Genql CLI against that SDL for the typed frontend query builder, writes Zod validators and input constraints/entry guards, then builds `@compallm/contract`. It runs without application startup, database access, migrations, network API calls, or Wiki publication. Install the contract package's Node dependencies first. Keep generated files checked in; repeating generation must produce identical artifacts.

Portal and Storybook import the same package through a live local link, including pnpm local-link overrides. Do not install copied file-dependency snapshots: regenerating the contract must immediately update both consumers without another dependency install. Auth helpers use generated EmailInput/EmailCodeInput directly, including the uppercase credential-delivery enum and cookie default. Provider forms use the actual Rust GraphQL input definitions and generated validators. Catalog display types come from Rust GraphQL objects. Register these named types in the schema without introducing placeholder queries or mutations: type availability does not imply an executable operation. Browser-only helpers compose generated validators and constraints rather than maintaining parallel rules.

## Type ownership

Genql is the sole generator of API models, arguments, selections and results, exported from `@compallm/contract/graphql`. Remove the standalone JSON-Schema-to-TypeScript interface renderer, generated form-types.ts/types.ts barrels and the unused schemas.ts alias. Zod may export inferred `...FormInput`/`...FormOutput` aliases for editable and normalized values; these are not independent API declarations. Consumers keep their local draft types for incomplete numeric text and UI-only state.

Before emitting validation artifacts, compare metadata definitions that exist in the live GraphQL SDL against that schema. Reject mismatched input field sets, scalar/list shapes, unsafe nullability, omission/default behavior and enum members. Domain restrictions may narrow GraphQL-allowed values. Validate custom scalar structure only with explicit mappings; unsupported mappings fail. All auth/provider input definitions are registered in the Juniper schema and checked against validation metadata, including types with no executable operation yet. Metadata absent from SDL fails generation; there is no form-only fallback. The compatibility check does not establish runtime availability. ContextTokens is a positive u32 custom scalar encoded as an exact JSON number, explicitly mapped to TypeScript number and integer validation metadata; ordinary GraphQL Int cannot cover its full range.

There is no contract/preview export or retained API snapshot. Use Genql input types and selected output projections, including string session/user/organization IDs. Remove unused REST response wrappers rather than recreating them. Provider draft enum labels may use lower-case values derived from generated enum types; convert to the schema's uppercase values at the submission boundary. Local helpers pick fields from generated schemas and retain only UI-specific draft handling.

The preview export, provider/display snapshots, and obsolete auth request aliases are removed. Forms use the generated EmailInput/EmailCodeInput and provider input validators directly. Generation and consumer checks cover the registered schema contracts; no form-only metadata is accepted. Provider operations remain unavailable; public email authentication uses these generated inputs. Before exposing updates, distinguish omitted values from explicit null in Juniper coercion; browser rejection alone cannot enforce the runtime contract.

## Runtime boundaries

Zod validates drafts/submissions locally; Rust remains authoritative. Draft guards allow deletion and incomplete editable values; final submission uses the full canonical schema. Normalization precedes validation. Preserve descriptions in generated schema documentation and TypeScript JSDoc. Detailed field-error messages/codes remain deferred: do not add independent UI messages or tooltips.

Ownership, permissions, uniqueness in persistent storage, tenant scope, and upstream checks stay server-side. Stateless cross-field provider rules have explicit browser equivalents. Adding a custom rule requires its export mapping and supported runtime behavior before generation succeeds.

## Verification

The pipeline is implemented for actual GraphQL inputs. The parallel provider DTO tree is removed. Generation supports missing artifacts and byte-identical repeated output. A temporary Rust OTP-length change propagated to the generated Zod validator and Storybook adapter, then the six-digit rule was restored. Existing offline checks and frontend lint/type checks/builds pass. CI regenerates and rejects stale tracked artifacts. Keep tests in the shared test suite; add no Storybook test runner. Leave Storybook available for manual validation. Backend startup and migration execution are excluded.
