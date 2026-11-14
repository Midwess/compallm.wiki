# Cedar policy authoring

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Permissions and authorization](https://github.com/Midwess/compallm/wiki/Authorization) → Cedar policy authoring

## Decision and status

Accepted: the frontend generates Cedar policy source and lets authorized users
inspect or edit that same source directly. Policy-write APIs accept a Cedar rules
string, which Core parses and validates. Visual and source editing share one
canonical unsaved source draft and synchronize in both directions. Portal uses
the official Cedar WASM engine in a dedicated worker for parsing and transformations.
Role creation, policy editing, and authorized source inspection use GraphQL.

## Source contract and responsibilities

The request's policy content is a Cedar source string. Role names, descriptions,
assignment identity and other operation metadata can
remain separate fields; a UI-only grants DTO is not the policy-content contract.
Responses return accepted Cedar source so either editing mode
can reopen it without reverse-engineering a server-generated policy.

The [capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
is proposed server-schema input. Filters preserve source; batch edits change only
matched editable statements and retain hidden grants and advanced constructs.

First-release grants for model.read and model.use apply to all models in the
active organization. Per-model grant selection is deferred. Generated source must
retain the organization boundary. Imported or advanced source still retains its
exact semantics; projection and formatting cannot discard resource conditions
or silently broaden an existing draft.

Frontend controls build Cedar, and direct edits update those controls through
Cedar parsing. The server does not reconstruct policies from a visual-editor DTO
or trust frontend validation. Rust parses the submitted policy set using
`cedar-policy`, validates it against the application-owned schema, and authorizes
the writer and organization/resource scope. A caller with `role.create` may publish supported policies broader than the caller's current grants; publishing does not require a permission-subset proof. Merely parsing a
well-formed `permit` cannot grant the caller authority to publish it. System-owned
rules and organization isolation cannot be replaced through a role-policy write.

PostgreSQL persists accepted source, policy identity, and assignments;
checked persistence conversions stay in that crate. Reads return source only to
actors allowed to inspect the policy. Permission snapshots contain accepted
server-validated authority; the server never signs unvalidated browser source.

## Role persistence

Store each organization role in `organization_roles` with composite primary key
`(organization_id, id)`, a required name, description, and `cedar_source TEXT`. Role IDs are positive application-generated
BIGINTs. Names are nonblank and unique within the organization, with case preserved;
descriptions default to an empty string. Organization deletion cascades to its roles.
No generic timestamps or duplicated visual projection are stored.

One source string may contain multiple Cedar statements; an empty policy set is
valid storage for a role granting nothing. Role construction validates Cedar syntax,
rejects unlinked templates, and strictly validates the source against the Core schema
before generating its ID. It preserves the input source; these checks do not establish
actor authority or organization scope. PostgreSQL does not parse Cedar. The
creation service checks `role.create`, rejects unsupported row-security expressions, and persists the exact source. New roles have no member assignments and do not invalidate existing sessions. Future policy updates must apply source and affected-session invalidation atomically. Preserve source verbatim.
Roles and groups have no edit revisions or optimistic-lock counters; the only
persisted authorization version belongs to user sessions. Cache parsed policy
sets by accepted source content hash, role identity, and compatible schema.

The role-table migration is schema-only and must not be executed as part of
ordinary verification. [Assignment/group tables](https://github.com/Midwess/compallm/wiki/Authorization-role-storage)
define the role/group records, default-role bootstrap, and membership enum
replacement. Role creation and metadata reads are implemented; editing, source inspection, and assignment workflows remain separate work.

## Bidirectional editing and draft integrity

Keep source text canonical in the shared [Form](https://github.com/Midwess/compallm/wiki/Portal-form). Form owns the editable source and commit timing; domain transforms and asynchronous parsing operate on explicit source snapshots. Switching editing modes alone never regenerates,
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
server parsing, schema validation, supported data-protection checks, and action authorization decide whether a save is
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
    Rust -->|Accepted| Commit[Commit source and affected session invalidation]
    Rust -->|Rejected| Repair
```

Explicit save sends the exact reviewed draft. Success updates source and
clears dirty state; failed validation or persistence preserves the
draft and changes no grants or session versions. Apply the accepted source
and affected session increments in the same short commit. Reopening reads persisted
source, not a lossy reconstructed permission list. There is no role/group edit-revision contract.

## Browser implementation

The [Cedar playground source](https://github.com/cedar-policy/cedar-website/blob/main/src/routes/policy-playground/SchemaAndPolicies.tsx)
uses `@cedar-policy/cedar-monaco-editor` and `@cedar-policy/cedar-wasm`.
Use official WASM parsing, schema validation, formatting, and JSON conversions;
Compallm owns the visual projection. The current React 19 Storybook preview uses
a native editor with Shiki and the official Cedar grammar because the Monaco
wrapper declares React 18 peers. Portal uses the same native editor with worker-owned
Cedar processing. A future Monaco integration requires compatibility verification.
Highlighting never establishes policy validity or authority.

Rust owns the application schema and exports it to the shared browser contract.
Pin compatible Rust/WASM language versions and verify parity with shared fixtures
covering conditions, annotations, Unicode, multiple statements, and rejected constructs.
Lazy-load editor/parser modules, reuse instances, debounce bounded drafts, and
associate results with the exact draft being validated. Slow validation must not replace newer edits.
Source/snapshot size limits and performance budgets remain owning-task gates;
editing and compilation stay outside the matching-version request fast path.

## Portal worker execution

Portal starts one module worker from main.tsx. The entry point at
portal/src/workers/cedar.ts initializes and reuses Cedar WASM, parses policies,
builds visual projections, normalizes and formats source, and applies complete
visual action batches. The main thread retains the Form draft, controller state,
network operations, and rendering. It sends structured-clone messages containing
source snapshots, action catalogs, retained statements, and request IDs; replies
contain results, parser diagnostics, or errors. Source remains in memory.

The worker reports readiness only after WASM initializes. Editor operations wait
for that handshake. Fatal startup/runtime errors reject outstanding work and
terminate the worker; the next explicit editor operation can create a fresh one.
Startup failure does not block unrelated Portal screens. Drafts remain available
for repair or retry, and backend validation and authorization remain authoritative.

The controller retains its 150 ms edit debounce and role/source/revision checks.
New edits and record changes cancel obsolete requests. Cancellation removes the
client subscription and can skip queued work; synchronous WASM already executing
cannot be interrupted by a cancel message. Its late result is ignored. Visual
batch edits run as one worker request. Formatting results are applied only to the
same active role lifecycle, revision, and source. HMR disposal terminates the
worker and rejects pending requests. No main-thread parser fallback is used.

## Acceptance

Visual edits appear in Cedar, direct valid edits appear in the visual projection,
and switching modes cannot widen or lose rules. Unmapped constructs remain intact
advanced blocks. Invalid edits block save and remain repairable. The API accepts
source without a frontend grants DTO, independently rejects invalid or unauthorized
policy publication, and returns reopenable source. Failed saves preserve drafts.
Accepted writes atomically invalidate affected sessions; rejected writes do not.
No implementation or migration execution is authorized by publishing this contract.
