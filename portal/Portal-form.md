# Form ownership and submission

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Form ownership and submission

## Ownership

The component library exports `createForm`, `Form.Root`, `useFormField`, and
`useFormValue`. React Hook Form owns editable values. A stable Form context carries
one form model; controls subscribe to their named value and relevant metadata.
The form model owns commit policy, validation, submitted snapshots, queues, and
reconciliation. Controllers perform domain operations and update shared confirmed
entities, session state, and navigation.

`createFormStore` keeps workflow state in Zustand and editable values in React Hook Form. Controller reads compose a snapshot lazily. Editing does not broadcast through the workflow store or rebuild a snapshot unless a consumer reads it. UI selectors declare the form paths they need; `useSyncExternalStoreWithSelector` keeps selected snapshots stable. Selectors without editable paths preserve workflow object identities, so replacing one confirmed record does not rebuild unchanged rows. Selectors that declare editable paths clone their selected form values to detect nested React Hook Form changes. Native text fields register refs and events without subscribing to values. Custom controls use `useController`; error parts subscribe by path. React Hook Form still checks shared observers internally for controlled subscriptions.

The commit coordinator retains confirmed baselines and in-flight snapshots because they represent different stages of an operation. It owns policy and reconciliation, while React Hook Form owns drafts and errors.

CollectionForms retains row Form models across virtual unmounts. A consuming feature controller owns/disposes the registry, and each row/form key identifies one editable model. Dirty drafts and in-flight saves survive control detachment; clean unmounted models are evicted. See [bounded rendering](https://github.com/Midwess/compallm/wiki/Portal-rendering).

## Binding controls

A base control with a registered `name` binds to the nearest Form. It reads its
value from that form and reports changes, blur, Enter, and Escape. Controls do not
call network clients or choose commit timing. Outside Form, or with an unregistered
name, callers manage ordinary values and listeners. Bound controls do not invoke
legacy value-writing callbacks.

Text, email, OTP, multiline/code editors, selections, selects, choice pickers,
header collections, effort mappings, and file/avatar controls support this boundary.
OTP and effort controls bind once. Header collections use `useFieldArray` for structure and native named fields for cell editing; stable row identities preserve focus. Picker searches remain local interaction state. Searches, filters, disclosure, and
navigation are not persisted form fields.

Scopes restrict registration to a named subtree while sharing the same React Hook Form
values. A model dialog can own `modelDraft` and a settings dialog can own `dialog`.
Their submission policies and pending operations are independent of the parent.
Portal context follows the React tree through popup and dialog portals.

## Commit policies

| Mode | Trigger |
| --- | --- |
| `change` | A completed change event. |
| `blur` | Leaving the field or committing with Enter. |
| `debounce` | A typing pause, with blur flushing the scheduled commit. |
| `complete` | A value passes the configured completion predicate, such as an OTP. |
| `button` | An explicit submit action. |

The default is button-only. At the form level, `button` suppresses all automatic
field policies, blur commits, and implicit Enter submission. Keyboard activation
of the submit button remains available. Multiline Enter continues to insert a
newline; Ctrl/Command+Enter reports a commit request. IME composition never commits.

A permitted trigger reads current form values and captures the selected boundary.
The feature validator uses generated Rust schemas. Invalid drafts remain editable.
Partial commits preserve omitted fields. Group submission calls one domain
operation; it does not combine several root GraphQL mutations.

## Results, failures, and lifecycle

Only one request per form is active. Compatible pending field changes coalesce;
uncommitted newer typing never enters a queue merely because a response arrived.
Controllers return confirmed values or explicitly report that an operation was
not accepted. Missing production integrations must not mark a draft saved.

The form applies returned values to the confirmed baseline. It replaces a visible
field only when its edit version still matches the submitted snapshot. Programmatic
reconciliation does not generate another commit. Rejections preserve drafts, pause
automatic submission, and allow explicit retry with current values. Settings API
failures use the shared error toast with the safe server message and an optional
Retry action; they do not render above the settings page. Field validation and
Cedar parser diagnostics remain contextual. Authentication
writes and uncertain outcomes are never replayed automatically.

Closing a form or changing its record cancels unsent commits and ignores obsolete
responses. Unmounting never creates a new write. Existing provider discard guards
remain responsible for navigation decisions. Secrets and upload objects remain in
memory and are cleared by their owning workflow. Form draft snapshots preserve
Blob/File references so uploads retain their bytes, media type, size, and identity.

Form and its controls render without browser globals. Browser listeners and
requests begin during lifecycle setup or user events. This supports SSR without
adding SSR infrastructure to Portal.

## Existing flows

Authentication requests submit email explicitly; valid complete codes trigger
verification. The controller retains the attempted-operation snapshot needed to
retry identity loading after confirmation without confirming twice. Role metadata
and Cedar source commit on blur, visual policy changes commit after domain
transformation, and Owner protections remain enforced. Selecting New role still
creates an empty persisted role before opening its editor.

User full names/usernames and organization names commit on blur, and selecting an avatar starts its direct upload and confirmation. Other settings preserve their existing change timing. Group creation happens on the sidebar add action. Group metadata commits on blur or Enter, and group member/role deltas commit on change. Provider/model
submission, chat send, and destructive confirmations remain explicit. Provider
non-secret drafts are projected to the URL; credentials and header values remain
memory-only. Unavailable provider and other integrations remain
unavailable. Storybook controllers provide offline examples through the same
contracts.

Storybook includes Form mode examples and one Form practice page with completion commits, delayed responses, error recovery, reset, standalone fields, and 1,000 registered inputs. Library lint,
type checks, builds, consumer controller checks, and manual previews validate the
integration; no Storybook interaction runner is required.

## Validation and error composition

Forms use generated Rust contracts. Complete boundaries can supply the official Zod resolver; partial boundaries parse the generated update schema against the changed patch and submit its parsed output. Keep cross-field rules within their complete validation group. A named trigger does not make a full-schema resolver validate only that field. Cedar normalization applies to submitted values; parsing tracks the visible draft and clears its pending state even when wire formatting differs.

Validate on blur or submission. After an error appears, changes revalidate that boundary. Generation supplies issue messages; the UI adds no message overrides or tooltip rules. Compose `Form.Error` or `FormField.Error` explicitly for each field or group. The part anchors a red circular badge with a white filled warning triangle inside the control’s upper-right corner and marks the field invalid with a red border. The badge expands into one red capsule containing the contract message for five seconds when an error appears. Hover or keyboard focus reopens it; Escape dismisses it. Expansion reveals the message toward the right and flips left near the viewport edge. The badge remains until the error clears. Accessible error descriptions remain available while the message is collapsed. Portaled positioning preserves field dimensions and respects dialog boundaries; reduced motion removes the reveal animation. API operation failures use toasts, including authentication and provider failures. Cedar parser diagnostics remain beside the editor.

Profile full name may be empty, username uses generated Rust validation and uniqueness checks, and email uses TextField variant `constant`. Constant fields do not bind to Form or emit edits and cannot receive focus or pointer interaction. Missing settings/chat contracts are registered without executable placeholder operations. Their runtime integration remains pending. Preference reset requires a future dedicated API; it is distinct from resetting an unsaved local form.
