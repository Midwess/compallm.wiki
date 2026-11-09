# Shared input validation

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Shared input validation

Rust owns input shapes, normalization, defaults, and validation. GraphQL inputs stay under `api/src/graphql` and are the sole source for generated validation contracts. There is no parallel `api/src/contract` DTO tree. Core retains domain invariants, and PostgreSQL owns state-dependent persistence and concurrency checks.

## Export and generation

Inputs derive Validify plus the project ExportValidation derive. ExportValidation uses Schemars for structural JSON Schema and reads the same Validify attributes for length/range constraints and normalization. It does not run validation. Resolvers still call `validify()` before Core execution. Unsupported validation/modifier attributes fail compilation instead of producing weaker rules.

Custom validators supply a sibling `<function>_contract()` with portable metadata. Browser runtime helpers explicitly implement named formats and collection rules; unknown formats/rules fail generation. Export Rust email-parser character classes and UTF-8 limits from the dependency, rather than guessing a JavaScript regex. Preserve Rust Unicode trim, ASCII-only lowercase, scalar-value length, exact decimal strings and u64 resource-ID strings. Modification order is restricted to supported trim-then-lowercase semantics. Optional provider form fields preserve omission and reject explicit null. Juniper input defaults and enum spelling must agree with the exported GraphQL input metadata.

`cargo run -p compallm-api -- generate` exports the live Juniper SDL and validation JSON Schema, invokes the local Genql CLI against that SDL for the typed frontend query builder, writes Zod validators and input constraints/entry guards, then builds `@compallm/contract`. It runs without application startup, database access, migrations, network API calls, or Wiki publication. Install the contract package's Node dependencies first. Keep generated files checked in; repeating generation must produce identical artifacts.

Portal and Storybook import the same package. Auth compatibility adapters reuse the generated EmailInput/EmailCodeInput rules and translate existing browser delivery naming without redefining constraints. Provider previews retain explicitly labeled TypeScript validation/type snapshots while provider GraphQL inputs remain undefined. These snapshots are not regenerated or synchronized with Rust, and their shape does not establish a future operation contract. Replace them with actual generated GraphQL input contracts when those inputs are implemented. Existing safe response/catalog display types also remain interim snapshots.

## Type ownership

Genql is the sole generator of API models, arguments, selections and results, exported from `@compallm/contract/graphql`. Remove the standalone JSON-Schema-to-TypeScript interface renderer, generated form-types.ts/types.ts barrels and the unused schemas.ts alias. Zod may export inferred `...FormInput`/`...FormOutput` aliases for editable and normalized values; these are not independent API declarations. Consumers keep their local draft types for incomplete numeric text and UI-only state.

Before emitting validation artifacts, compare metadata definitions that exist in the live GraphQL SDL against that schema. Reject mismatched input field sets, scalar/list shapes, unsafe nullability, omission/default behavior and enum members. Domain restrictions may narrow GraphQL-allowed values. Validate custom scalar structure only with explicit mappings; unsupported mappings fail. Definitions not yet reachable from the live schema are reported as form-only rather than claimed as checked API inputs. Currently EmailInput/EmailCodeInput and their enum are form-only: the endpoint exposes only Query and Session.

Retain existing provider and safe response/type snapshots behind an explicitly named `@compallm/contract/preview` export. The preview barrel is static compatibility code, not generated API types. Portal and Storybook may use it while their operations remain pending; migrate each usage to Genql-selected data or actual GraphQL inputs as those contracts are exposed. Do not recreate the generic contract/types API. Schema and API-validation structure remain Rust-owned; snapshot exceptions remain explicit.

The type-ownership cleanup and compatibility gate are implemented. Old generated declarations and compiled files are removed. Missing generated artifacts recreate byte-identically, compatibility diagnostics reject contract drift in a local schema fixture, and consumer checks/builds pass. Current auth metadata is explicitly reported as form-only until its operations expose the input types. No operations or business validation behavior are added in this cleanup.

## Runtime boundaries

Zod validates drafts/submissions locally; Rust remains authoritative. Draft guards allow deletion and incomplete editable values; final submission uses the full canonical schema. Normalization precedes validation. Preserve descriptions in generated schema documentation and TypeScript JSDoc. Detailed field-error messages/codes remain deferred: do not add independent UI messages or tooltips.

Ownership, permissions, uniqueness in persistent storage, tenant scope, and upstream checks stay server-side. Stateless cross-field provider rules have explicit browser equivalents. Adding a custom rule requires its export mapping and supported runtime behavior before generation succeeds.

## Verification

The pipeline is implemented for actual GraphQL inputs. The parallel provider DTO tree is removed. Generation supports missing artifacts and byte-identical repeated output. A temporary Rust OTP-length change propagated to the generated Zod validator and Storybook adapter, then the six-digit rule was restored. Existing offline checks and frontend lint/type checks/builds pass. CI regenerates and rejects stale tracked artifacts. Keep tests in the shared test suite; add no Storybook test runner. Leave Storybook available for manual validation. Backend startup and migration execution are excluded.
