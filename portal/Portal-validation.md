# Shared input validation

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Shared input validation

Rust owns normalization and domain validation through Validify and the stateless helpers in `compallm-utils`. Core composes domain invariants; PostgreSQL owns state-dependent persistence and concurrency checks.

Initial email request and confirmation DTOs are implemented. GraphQL input DTOs live under `api/src/graphql` and derive `GraphQLInputObject` plus Validify. Resolvers explicitly call `validify()` on mutable inputs before Core execution, normalizing before validation. Share an input type when operations accept identical fields; create distinct inputs when the allowed fields or semantics differ. Core independently retains domain invariants for internal callers. Do not duplicate application rules in GraphQL-specific validator attributes.

Input derives alone do not export validation attributes or invoke Validify. The metadata mechanism that produces matching TypeScript runtime rules remains an explicit generation requirement; this type foundation does not restore the retired derive or implement a replacement exporter. Update inputs requiring omitted/null/value distinctions must preserve those states through normalization and conversion before exposure.

The schema-generation derive and its toolchain are removed during API cleanup. Runtime Zod schemas, browser adapters, and UI types still consumed by offline forms remain in `@compallm/contract` as interim snapshots. They have no network client or generation command. They are not new frontend rules or evidence of a working API. Portal and Storybook use the same package; Storybook remains independent of the backend.

The planned GraphQL generator exports Rust-owned validation metadata alongside the schema. GraphQL Code Generator produces operation types and documents; GraphQL types alone cannot express normalization or every Validify constraint. Preserve Unicode scalar-value lengths, exact decimals, custom URL/header/email policies, defaults, and omitted-versus-null semantics. Unsupported export rules must fail generation rather than disappear. Descriptions remain in generated TypeScript JSDoc.

Email uses the shared Rust parser, trimming and ASCII-only lowercasing. OTP input retains six-ASCII-digit constraints. Provider forms retain name, connection, model, pricing, header uniqueness, and effort rules from their existing runtime snapshots. Detailed application error-message generation remains deferred. Stateful authorization, uniqueness, ownership, and upstream checks stay on the server.

UI drafts may remain strings and preserve incomplete editable values. Final submission uses the canonical contract. No independent form regexes, hard-coded limits, or speculative validation messages are introduced during transport cleanup.

The single Cargo generation entry point and replacement exporters remain planned; see [application API](https://github.com/Midwess/compallm/wiki/API-reference). Ordinary startup, builds, and component previews do not generate or publish contracts. Compile the retained shared package with `npm --prefix libs/contract run build`. Validate Storybook with lint, type checks, builds, and manual inspection; add no library test runner.
