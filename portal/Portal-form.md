# Form ownership and submission

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Form ownership and submission

## Ownership

The component library exports `createForm`, `Form`, `useFormField`, and
`useFormValue`. TanStack Form owns editable values. A stable Form context carries
one form model; controls subscribe to their named value and relevant metadata.
The form model owns commit policy, validation, submitted snapshots, queues, and
reconciliation. Controllers perform domain operations and update shared confirmed
entities, session state, and navigation.

`createFormStore` composes existing controller subscription snapshots from
workflow state and TanStack values. Editable keys are removed from the underlying
Zustand store. Reads include those keys through a projection; controller hydration
and derived updates write through to TanStack. There is one editable value source.
Confirmed baselines and in-flight snapshots are separate because they represent
different stages of an operation.

## Binding controls

A base control with a registered `name` binds to the nearest Form. It reads its
value from that form and reports changes, blur, Enter, and Escape. Controls do not
call network clients or choose commit timing. Outside Form, or with an unregistered
name, callers manage ordinary values and listeners. Bound controls do not invoke
legacy value-writing callbacks.

Text, email, OTP, multiline/code editors, selections, selects, choice pickers,
header collections, effort mappings, and file/avatar controls support this boundary.
Composite controls bind once; their internal digits, collection rows, and picker
searches retain local interaction behavior. Searches, filters, disclosure, and
navigation are not persisted form fields.

Scopes restrict registration to a named subtree while sharing the same TanStack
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
memory and are cleared by their owning workflow.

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

Settings preserve their existing change timing. Group creation, provider/model
submission, chat send, and destructive confirmations remain explicit. Provider
non-secret drafts are projected to the URL; credentials and header values remain
memory-only. Unavailable provider, group, profile, and other integrations remain
unavailable. Storybook controllers provide offline examples through the same
contracts.

Storybook includes Form mode examples and one Form practice page. Library lint,
type checks, builds, consumer controller checks, and manual previews validate the
integration; no Storybook interaction runner is required.
