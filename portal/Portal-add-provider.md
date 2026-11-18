![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Provider configuration

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Provider configuration

The library exports `CreateProviderPage`, `createCreateProviderStore`, and the
`CreateProviderController` interface. Consumers create one stable controller
and supply it through the public `CreateProviderControllerContext`. The page
reports intents; consumers own discovery, navigation, credentials, and API
operations. Storybook controllers use local sample data without upstream calls.
Provider persistence and connection-test integration remain planned.

Input checks use the generated [shared contract](https://github.com/Midwess/compallm/wiki/Portal-validation).
Local draft state is adapted to contract values before validation. Generated input guards
reject invalid typed or pasted characters and overlong values for names, paths, keys,
effort values, context numbers, prices, and headers. Clearing a field and entering
a partial decimal remain possible; final validation gates saving. Registry identities,
model operations, capability and effort types come from the Rust-generated API
package. Request adapters validate creation and replacement payloads without sending
requests. Registry loading and provider persistence remain planned.

## Connection configuration

A connection owns its name, base URL, credential, avatar, and ordered custom
headers. Choosing a provider scopes its catalog and supplies editable defaults;
provider identity does not determine every model's protocol. No provider-level
mode, protocol, or user-configurable timeout is required by the library flow.
Concrete upstream clients still require bounded request timeouts.

Connection names are required and limited to 120 characters. Base URLs are
required, limited to 512 characters, and must be absolute HTTP or HTTPS URLs
with a hostname, without whitespace, embedded credentials, query, or fragment.
A base path and explicit port are allowed. API keys contain at most 512
characters and no whitespace. A key is required for creation and cloning;
an empty replacement key while editing preserves the saved credential.
Invalid connection fields prevent saving and connection testing.
API keys are masked by default. A visibility toggle reveals only the currently
entered key; it does not retrieve an existing saved credential. Visibility is
local to the mounted connection form and is not persisted.

Credentials and custom header values remain in memory. Headers can contain
secrets and must never enter URL parameters, logs, or ordinary read responses.
An empty new header entry is not saved. Entering its key creates an editable
entry, and reordering preserves its key/value pair and stable identity.
Header names contain at most 128 characters and are case-insensitive and unique,
and must match the HTTP field-name token grammar without surrounding whitespace. Values accept HTTP field-content
bytes (horizontal tabs, spaces, visible ASCII, and Latin-1 bytes); other control
characters, line breaks, DEL, and characters above Latin-1 are rejected.
Authorization values require an authentication scheme with HTTP token syntax.
Credentials, when present, use token68 or comma-separated authentication
parameters with token or quoted-string values. Basic and Bearer require their
token68 credentials; Bearer tokens cannot contain whitespace. Invalid headers
prevent saving and connection testing. Registered header cells retain editable drafts; generated schemas report invalid names or values at the collection boundary. Basic and Bearer inputs also reject
invalid credential characters and embedded whitespace, while permitting partial
values during entry. Editing may temporarily leave a name or value incomplete;
complete validation still gates saving and testing. This checks syntax, not
credential validity. Avatar selection reports a file to the consumer; the library
provides a local preview rather than uploading it. Remote avatar persistence
and accepted upload policy remain unresolved.

## Text models and endpoint paths

Adding models supports text generation through three explicit operations:
`openai_chat_completions`, `openai_responses`, and `anthropic_messages`.
The chosen operation initializes the draft protocol; the model editor does
not offer an independent protocol selector. Media and arbitrary protocol
configuration are outside this library flow.

Every model has an editable endpoint path. Defaults are `/chat/completions`,
`/responses`, and `/messages`, respectively. Only a path is accepted: no scheme,
host, query, fragment, or traversal segments. Append it to the connection's base
URL while retaining the base path prefix and normalizing the joining slash.
For example, `https://api.openai.com/v1` and `/responses` produce
`https://api.openai.com/v1/responses`. Never resolve a leading slash by replacing
`/v1`. Generated input guards reject invalid characters and overlong entries. Incomplete
values needed during entry remain editable, and final validation prevents saving them.

Upstream model identifiers contain 1–512 printable ASCII characters without whitespace.
Preserve the exact vendor identifier, including dots, slashes, or colons.
Custom endpoint paths contain at most 40 characters, including the leading `/`,
and use the same characters within slash-separated segments. The editor retains
the leading slash. Existing endpoint safety checks still reject traversal.

New drafts default to a required positive maximum context window of 250,000
tokens (at most 4,294,967,295). The editor does not configure a maximum output-token limit. Default
context and endpoint values alone do not make a new draft dirty.
The draft also owns effort-name mappings and three explicit token prices. Effort maps
associate Low, Medium, High, Xhigh, and Max with model-specific request values.
Each configured effort value contains 1–25 ASCII letters, digits, hyphens, or underscores. Whitespace and other
punctuation are rejected. Empty values remain unconfigured.
The form calls this configuration Thinking efforts. Contextual help explains
that increasing reasoning effort can use more time and tokens, that mappings
must match values accepted by the upstream model, and that empty levels remain
unconfigured.
An empty mapping means unsupported or unconfigured; `None` is only an editing
hint and is never submitted as a mapped value. Levels are configured sequentially: users may edit configured levels or the
first unconfigured level, but cannot skip ahead. Clearing a level also clears
later mappings. Navigating between available levels retains entered mappings. Prices are nonnegative decimal strings in USD per million
input, output, and cache-read tokens; explicit zero is valid, while missing,
blank, or over-precision rates cannot enable a model. Rates are less than one trillion and accept up to 18
decimal places and 28 total digits, stay as decimal strings, and reject text, signs, exponent notation,
and separators. The editor identifies USD per million tokens and explains that
zero represents a free rate.

Each model may declare capability flags: text, vision, PDF, audio input, video
input, image generation, audio generation, web search, reasoning, tool calling,
forced tool choice, and structured output. Missing declarations enable no
capabilities. The selected operation and declared capabilities are independent;
capability flags do not establish a supported endpoint or permission.
Model-type selections combine with OR within their group, and capability
selections combine with OR within their group. The model-type and capability
groups combine with AND; an empty group imposes no restriction. Enabled-status
and search filters also constrain the result. Clearing filters
preserves configuration and model selection. Filtering never invents capability
metadata or changes configured models.

Catalog models are configured only when explicitly enabled. Search and enabled
or protocol filters do not remove configured models. Select-all changes only
matching selectable rows; its state derives from those rows. Clearing filters
preserves searches, configuration, and model selection. Catalog defaults never
overwrite explicit edits.

## Controller integration

Form owns connection fields, headers, avatar selection, and model drafts through
React Hook Form values. The controller owns URL projection, discovery, domain transforms,
filters, and operation state. Named controls report to their nearest Form; Form
passes explicit snapshots to submit operations. Model dialogs have a separate
submission scope over the shared model draft. See [Form ownership](https://github.com/Midwess/compallm/wiki/Portal-form). Optional capability callbacks
allow existing consumers to adopt new connection controls without changing
unrelated authentication or organization scopes. Preview controllers implement
all supported actions. Legacy mode/protocol members remain compatibility data
until consumers adopt model-specific operation and path fields.

Model dialogs ignore outside clicks. Cancel, Close, and Escape request dismissal;
a changed draft requires `Dialog.Discard` confirmation. Dismissal leaves the
configured model unchanged. The selected operation's default path alone does
not make a new draft dirty.

Saved-provider management compares connection/model values with a non-secret
snapshot. Searches, filters, and test results do not make a saved provider dirty.
A blank replacement credential preserves the existing key. Cloning copies
configuration and prices into a separate draft, adds a ` clone` suffix, clears
the credential, and does not copy prior test results or router bindings.

Connection tests are optional, invalidate on configuration changes, and never
establish authorization or guarantee later inference success. Consumers supply
safe errors and own cancellation. The existing portal reports unavailable
backend operations rather than simulating production success. Its URL controller
owns workflow addresses and non-secret draft restoration; API keys, header
values, and avatar files remain memory-only. See [URL state](https://github.com/Midwess/compallm/wiki/Portal-url-state) and
[the planned API contract](https://github.com/Midwess/compallm/wiki/Provider-contract).
