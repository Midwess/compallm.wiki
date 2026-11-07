# Shared input validation

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Shared input validation

Decision: accepted. Implementation: shared provider and authentication input contracts are implemented; provider endpoints remain planned.

Rust owns input constraints. Stateless validators and their sibling contract
exporters live in `compallm-utils`: email parsing and policy export in `email`,
and shared field syntax, limits, and schema constraints in `input`. Core entities,
HTTP requests, and contract types call these helpers directly. Core owns domain
invariants and composes the applicable rules; Utils has no dependency on Core.
Validators and their exporters preserve the same accepted values, error codes,
normalization, and generated contracts across consumers.

Validify executes server validation; a contract macro
exports the same constraints into Utoipa/OpenAPI. Orval generates runtime Zod
validators alongside request types. `@compallm/contract`, under `libs/contract`,
contains generated code and explicit adapters for custom rules. Portal and the
component library import its public exports. Storybook uses the package offline
without API calls or Rust execution.

Supported length, range, and pattern constraints must preserve accepted values.
String length counts Unicode scalar values, matching Validify; JavaScript UTF-16
length must not silently replace that rule. Custom URL, HTTP header, decimal, and
normalization policies need explicit export support. Unknown validation rules or
modifiers fail generation instead of disappearing. Nested request references and
optional update fields retain their shared constraints; omission is distinct from
explicit null. Provider operations are schema-only until handlers are implemented. Rules requiring database state,
authorization, or upstream services remain server checks.

Provider input contracts cover connection names, base URLs, write-only API keys,
model identifiers, endpoint paths, effort mappings, positive context limits, and
exact decimal-string prices. Header names are limited to 128 characters. Header syntax and case-insensitive uniqueness are
shared collection checks. Pricing rejects amounts at or above one trillion USD
per unit and accepts at most eight fractional digits, consistent with Core.
Create requires a credential; editing can omit a replacement to preserve the
stored credential. Model names are unique within a connection.

Exporting provider input components does not expose provider endpoints. Management,
credential persistence, and connection-test integration remain planned as described
in the [provider contract](https://github.com/Midwess/compallm/wiki/Provider-api-contract).
No migration is needed for shared validation.

UI drafts remain strings while editing. Explicit adapters build contract-shaped
values, preserving decimal strings and converting context limits only after checking
their syntax. Empty optional effort values are omitted. Generated input guards reject
typed or pasted characters and values that exceed supported limits before updating
the draft. Guards allow deletion and incomplete values needed for entry, including an
empty number or a trailing decimal point. Rust custom-rule exporters describe any
distinct entry pattern alongside the final constraint; components do not repeat regexes
or limits. Final validators still determine field errors and submission eligibility,
including URL completeness, required values, numeric ranges, and collection rules. Dirty-state detection, focus, filters, pending requests, and sequential
editing behavior remain local. Native constraints must come from exported metadata
where they accurately express the rule; they must not duplicate hard-coded limits.

`cargo run -p compallm-api -- generate` refreshes contracts without starting the
application, executing migrations, or publishing the Wiki. Generated schemas remain
committed so standalone Storybook builds need no backend. Verify Rust business-rule
boundaries and cross-language accepted/rejected fixtures in the shared test suite.
Validate the library with lint, type checks, builds, and manual Storybook inspection;
do not add library test runners or interaction suites.

The contract package builds ESM and declarations with `npm --prefix libs/contract run build`.
Portal and library installation prepare this dependency automatically. Ordinary contract
generation also rebuilds it. Storybook and Portal exclude the local contract package
from Vite dependency prebundling so regenerated exports reload without stale cached schemas.
Portal explicitly prebundles the contract package’s Zod dependency at startup. This
prevents visiting a lazy-loaded route from discovering Zod late and triggering a full-page reload. Rust/TypeScript parity checks run with
`cargo test -p compallm-test --test input_contract` and
`node --test test/tests/input_contract.mjs test/tests/provider_api_contract.mjs` after generation.
Custom validators provide a sibling `<function>_contract` exporter; standard length and
range attributes need no repeated schema annotation. The derive currently supports
concrete named structs, string and optional-string lengths, numeric ranges,
custom exporters, and trimming. Nested references and bounded arrays retain shared
field validation. Provider contract fixtures cover nested creation, replacement,
and PATCH requests in Rust and TypeScript.
Unsupported rules fail rather than becoming advisory comments. Authentication uses the same contract path for signup/signin email requests and
OTP confirmation. The explicit browser email adapter
preserves the existing Rust `email_address` policy, including quoted local parts,
domain literals, supported Unicode, and byte limits. The Rust dependency supplies
the character classes and limits; the adapter implements its parsing structure. Export trimming and ASCII-only
lowercasing from the Rust request rules. Native browser email syntax and route-local
regexes must not add a conflicting policy. Shared acceptance fixtures verify the
adapter against Rust before use. OTP entry length and accepted characters come from
the generated confirmation contract in production and Storybook previews.

## Cedar policy input

[Policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring)
accepts Cedar source strings generated and edited in the frontend. The browser
uses official Cedar WASM against the exported application schema for authoring
feedback; Rust independently parses, schema-validates, and authorizes publication.
This planned behavior does not replace shared Rust input constraints or add
independent frontend business-validation messages.
