# Cedar policy authoring

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Permissions and authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Cedar policy authoring

## Decision and status

Accepted: the frontend generates Cedar policy source and lets authorized users
inspect or edit that same source directly. Policy-write APIs accept a Cedar rules
string, which Core parses and validates. Visual and source editing share one
canonical unsaved source draft and synchronize in both directions. Implementation
is planned; the Penpot task demonstrates the interactions before application work.

This changes policy authoring and its input contract. It does not change the
accepted u32 session-version check, automatic permission revalidation, custom-role
and group scope, or server ownership of authorization decisions.

## Source contract and responsibilities

The request's policy content is a Cedar source string. Role names, descriptions,
assignment identity, expected persisted revision, and other operation metadata can
remain separate fields; a UI-only grants DTO is not the policy-content contract.
Responses return accepted Cedar source and its revision so either editing mode
can reopen it without reverse-engineering a server-generated policy.

The [capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
is proposed input to the server-owned action/schema contract. Filtering capabilities
never changes source or grants. A batch edit changes only the explicitly matched,
editable action statements and preserves hidden selections and advanced source;
it does not synthesize a wildcard grant for an entire resource type.

First-release grants for model.read and model.use apply to all models in the
active organization. Per-model grant selection is deferred. Generated source must
retain the organization boundary. Imported or advanced source still retains its
exact semantics; projection and formatting cannot discard resource conditions
or silently broaden an existing draft.

Frontend controls build Cedar, and direct edits update those controls through
Cedar parsing. The server does not reconstruct policies from a visual-editor DTO
or trust frontend validation. Rust parses the submitted policy set using
`cedar-policy`, validates it against the application-owned schema, and authorizes
the writer, organization/resource scope, and delegation ceiling. Merely parsing a
well-formed `permit` cannot grant the caller authority to publish it. System-owned
rules and organization isolation cannot be replaced through a role-policy write.

PostgreSQL persists accepted source, policy identity/revision, and assignments;
checked persistence conversions stay in that crate. Reads return source only to
actors allowed to inspect the policy. Permission snapshots contain accepted
server-validated authority; the server never signs unvalidated browser source.

## Role persistence

Store each organization role in `organization_roles` with composite primary key
`(organization_id, id)`, a required name, description, `cedar_source TEXT`, and a
positive BIGINT `revision` starting at 1. Role IDs are positive application-generated
BIGINTs. Names are nonblank and unique within the organization, with case preserved;
descriptions default to an empty string. Organization deletion cascades to its roles.
No generic timestamps or duplicated visual projection are stored.

One source string may contain multiple Cedar statements; an empty policy set is
valid storage for a role granting nothing. PostgreSQL does not parse Cedar. The
future publication service validates source, organization scope, and writer authority
before a conditional revision update and affected-session invalidation. The source
is preserved verbatim. Revision exhaustion rejects the edit rather than wrapping.
Role revision is separate from the session's u32 authorization version.

The role-table migration is schema-only and must not be executed as part of
ordinary verification. Assignment/group tables, built-in-role representation,
replacement of the membership role enum, and runtime publication remain separate
work. This addition does not enable custom grants or approve unresolved policy rules.

## Bidirectional editing and draft integrity

Keep source text canonical. Switching editing modes alone never regenerates,
formats, saves, or changes it. A visual edit updates the corresponding Cedar
statements, and a successful parse of direct edits updates the visual projection.
Support multiple statements, `permit`/`forbid`, principals, actions, resources,
conditions, and annotations according to the accepted application schema.

A finite set of form controls cannot faithfully express every Cedar expression.
The projection must preserve expressions it cannot simplify as explicit advanced
Cedar blocks tied to their source, not drop them or infer broader permissions.
Users can edit those blocks directly and still change other representable controls.
Do not claim arbitrary Cedar converts losslessly into simple checkboxes. Comments,
annotations, untouched statements, and conditions survive mode switching; explicit
formatting may change whitespace but must preserve semantics. Publish the exact
visual mapping and supported editing operations before implementation.

Incomplete or invalid code stays in the unsaved draft with source diagnostics.
Do not project it into seemingly valid controls, restore older source silently,
or save it. Identify the last valid projection as stale and retain the user's
code while they repair it. Browser parse/schema validation improves feedback;
server parsing, schema validation, and delegation checks decide whether a save is
accepted. Detailed application field-error messages remain governed by the shared
Rust contract; parser diagnostics are Cedar syntax/schema feedback, not a new UI
business-validation implementation.

```mermaid
flowchart LR
    Visual[Visual edit] --> Draft[Canonical Cedar source draft]
    Code[Direct Cedar edit] --> Draft
    Draft --> Parse[Browser Cedar parse and schema validation]
    Parse -->|Valid| Projection[Update visual projection and preserve advanced blocks]
    Parse -->|Invalid| Repair[Keep source and show diagnostics]
    Projection -->|Next visual edit| Visual
    Draft -->|Save valid draft| API[API receives Cedar rules string]
    API --> Rust[Rust parse, schema, scope, and delegation checks]
    Rust -->|Accepted| Commit[Commit source revision and affected session invalidation]
    Rust -->|Rejected| Repair
```

Explicit save sends the exact reviewed draft. Success updates source/revision and
clears dirty state; failed validation or a concurrent-edit conflict preserves the
draft and changes no grants or session versions. Apply the accepted source revision
and affected session increments in the same short commit. Reopening reads persisted
source, not a lossy reconstructed permission list. Policy-source revision and
session authorization version have distinct responsibilities.

## Browser implementation reference

The supplied [Cedar playground](https://cedarpolicy.com/en/playground) has public
[website source](https://github.com/cedar-policy/cedar-website). Its current
[policy editor component](https://github.com/cedar-policy/cedar-website/blob/main/src/routes/policy-playground/SchemaAndPolicies.tsx)
imports `CedarPolicyEditor` from `@cedar-policy/cedar-monaco-editor` and
`checkParsePolicySet`/`validate` from `@cedar-policy/cedar-wasm`. Its package manifest
also includes `monaco-editor` and `@monaco-editor/react`. These source imports are
the reference; historical README editor descriptions are not authoritative.

Use the official [Cedar WASM bindings](https://github.com/cedar-policy/cedar/tree/main/cedar-wasm)
for browser parsing, schema validation, formatting, and policy JSON/text conversions.
Use `@cedar-policy/cedar-monaco-editor` for the React source editor, subject to
verifying compatible React/Monaco/WASM versions in Portal. The wrapper does not
provide a complete visual-policy builder or inverse projection; Compallm owns that
adapter over Cedar's parsed representation, not an independent regex parser.

The current React 19 Storybook preview uses a shared native source editor with
Shiki highlighting and the official Cedar TextMate grammar. The Monaco wrapper
currently declares React 18 peers; do not force that dependency into the preview.
Portal editor integration remains planned pending compatibility verification.
Coloring is separate from official WASM parsing and server schema validation.

The application schema remains Rust-owned and is exported through the shared
contract; the browser does not invent an independent authorization schema. Pin
compatible Rust and WASM language features and verify acceptance parity with shared
fixtures, including conditions, annotations, Unicode, multiple statements, and
rejected schema constructs.

Load Monaco and WASM only when the editor is needed; reuse workers/module instances
and debounce parsing for a bounded draft size. Keep results associated with their
draft revision so slow validation cannot overwrite newer edits. Editing and policy
compilation are not part of the matching-version protected-request fast path.
Numeric source/snapshot limits and performance budgets remain owning-task gates.

## Acceptance

Visual edits appear in Cedar, direct valid edits appear in the visual projection,
and switching modes cannot widen or lose rules. Unmapped constructs remain intact
advanced blocks. Invalid edits block save and remain repairable. The API accepts
source without a frontend grants DTO, independently rejects invalid or unauthorized
policy publication, and returns reopenable source. Conflicts preserve drafts.
Accepted writes atomically invalidate affected sessions; rejected writes do not.
No implementation or migration execution is authorized by publishing this contract.
