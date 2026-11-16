![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Component library

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Component library

The npm package in `libs/storybook/` supplies reusable React components and pages to the portal. Components are defined in `src/components/`; page compositions in `src/pages/` reuse those components. Stories import the production implementations and provide sample data.

## Package contract

Publish ESM JavaScript, TypeScript declarations, and compiled styles. React and React DOM are peer dependencies. Keep the library build separate from the static Storybook build. Consumers import supported package entry points rather than private source paths.

`npm run dev` runs Storybook through Vite with Tailwind compilation and CSS hot updates. Preview scanning includes components, pages, stories, and Storybook configuration; no separate CSS build is required when editing utilities. `npm start` runs the same preview server.

`npm run build` produces minified, tree-shakeable ESM, declarations, and minified Tailwind output. Scan production components and pages for the package stylesheet; preview-only utilities and Storybook code remain outside the published library. `npm run build:storybook` separately builds preview demos and the route examples.

`npm run lint:check` includes the Tailwind language server diagnostics for library source, stories, and Storybook configuration. `npm run lint:tailwind` runs that check alone. The frontend CI job runs the same check through `lint:check`.

Portal's Vite development server resolves the library's public package entries
through the `compallm-source` export condition. JavaScript and styles then come
from the same source used by Storybook, with Tailwind compilation and hot updates
owned by Portal's Vite server. No manual library rebuild is needed for source
edits to appear in Portal development. Production bundles and ordinary package
consumers continue using compiled library exports; build the library before
production bundling or checking its published declarations.

Portal's pnpm settings override the local Storybook file dependency with a direct
`link:../libs/storybook`. A packed file-dependency snapshot contains published dist
assets only, while development's compallm-source exports point into src; that
snapshot cannot serve source files or follow source edits. Keep npm's file dependency
compatible and use the direct link for pnpm development. Install the library's own
dependencies before starting Portal. Production still selects compiled exports and
requires the library build; do not make development depend on a copied src snapshot.

Consumers create a stable controller and wrap pages in the public `AuthControllerContext` from `@compallm/storybook/context`. Pages read the controller from context and do not accept a controller prop or create their own provider. The controller exposes a stable store and explicit event/action methods. Export a factory function that initializes a fresh vanilla Zustand store from library defaults and optional caller overrides. The interface does not require inheritance; a consumer class can implement it.

Pass the stable controller through scoped React Context. Context carries the instance, not a copy of its changing state. UI parts use selectors to subscribe to individual values; avoid whole-store subscriptions at page or form roots. Subscribe to primitive or stable derived values, and use shallow comparison when combining values into a new object. Changing a field or countdown must not rerender unrelated page sections. Local focus and disclosure state can remain in base components.

Named editing controls report events to Form. Form owns editable values, commit timing, validation, and response reconciliation; controllers own domain operations, confirmed application state, and workflow transitions. The [Form contract](https://github.com/Midwess/compallm/wiki/Portal-form) defines binding, partial submission, recovery, and standalone behavior. Keep API clients, authentication storage, application routing, and provider credentials outside the library. Consumer-created controllers are initialized once per page instance. Preview classes implement the same interfaces without a backend, and their owner starts and cleans up timers and pending-operation guards.

## Shared primitives

Reusable controls and interaction surfaces live in `src/components`, with
supported package exports and independent stories. Feature pages compose them
rather than maintaining their own checkbox, searchbox, field, table, dialog,
or popup implementations. Use explicit roots such as `Dialog.Root`, `Popup.Root`, `Table.Root`,
`Form.Root`, `FormField.Root`, `FormSection.Root`, `Searchbox.Root`, and
`KeyValueEditor.Root`. Use named parts such as `Dialog.Content`,
`Dialog.Header`, `Dialog.Title`, `Dialog.Body`, and `Dialog.Footer`; page code
supplies children and domain callbacks. Distinct alert-dialog and menu
components express different interaction contracts without mode flags.

Dialog primitives own native modal focus containment, Escape dismissal requests,
and focus restoration. Outside clicks do not dismiss dialogs. Including `Dialog.Discard` adds automatic
discard confirmation to dismissal requests. Consumers include that part only
when confirmation is required; they do not implement a separate warning dialog.
Confirming discard requests `onOpenChange(false)` from the root; keeping changes returns
to the original dialog. Alert dialogs
provide explicit confirmation actions. Popup primitives own menu dismissal,
keyboard navigation, positioning, focus restoration, and shared entrance motion.
`Popup` composes Base UI Menu with non-modal behavior. Opening a menu leaves page
scrolling and outside controls available. Outside interaction dismisses the menu;
selection and Escape restore focus appropriately, while Tab continues keyboard
navigation. Submenus support pointer travel, arrow keys, and text navigation.
Portaled positioning avoids ancestor clipping and adjusts to viewport edges.
Single-choice filters use `Popup.RadioGroup` and `Popup.RadioItem`; selection
closes the entire menu. `Popup.CheckboxItem` reports `onCheckedChange` and stays
open for multiple choices. Controllers own filter values; opening, dismissing,
and clearing filters do not change policy source.
Select fields compose `Select.Root`, `Select.Trigger`, `Select.Value`,
`Select.Content`, and `Select.Item` over Base UI Select. The option-list
`Dropdown` and `Select.Control` compose these same parts. Searchable multiple
selection uses `ChoicePicker.Root`, `Trigger`, `Content`, `Input`, `List`,
`Item`, and `Empty` over Base UI Combobox; `ChoicePicker.Control` supplies
the complete standard picker. Tooltip and Popover expose Root, Trigger,
and Content parts, with Control compositions for compact usage. Single-value selects close after selection and omit the multi-selection check indicator.
Their selected labels clamp to two lines and remain left-aligned.
Choice pickers retain multi-selection indicators and stay open while toggling values.
Selects and choice pickers retain listbox semantics; each primitive owns its interaction lifecycle. Menus, selects,
and choice pickers share `FloatingMotion` for entrance and immediate dismissal.
Page code supplies values and domain callbacks without implementing keyboard,
outside-click, positioning, or exit-animation behavior. Dialog content supplies
`FloatingContainerContext` so floating controls mount within the active native
dialog; they remain inside its focus boundary. Ordinary pages use the document
portal container. Closing a control or unmounting its owner removes its popup
immediately.
Fields associate labels and inputs; searchboxes include decorative SVG search
icons. Checkboxes preserve native input semantics with SVG state indicators.
Table parts preserve native table semantics and share overflow handling.
`Table.Content` accepts column definitions with an ID, optional sizing classes,
and `visibilityClassName`, such as `hidden md:table-cell`. Headers and cells
reference that ID through `column`; the shared implementation applies visibility
to the column, header, and body cells together. Tables fit their container, and
shared cells constrain overflowing content while preserving column gutters.
Callers can explicitly clamp multiline content inside a cell. Full-width cells
and category headers adapt their spans to the visible header columns when the
viewport changes. Consumers retain responsibility for choosing essential columns
and providing accessible names for controls.
Feature controllers retain request, validation, navigation, and persistence
responsibilities; shared primitives do not import feature state.

`Table.Category` extends the shared shadcn-style native table composition with
grouping and disclosure. Callers supply the label, count, action slot, rows,
and optional controlled expansion state. The shared part owns category behavior;
permission pages do not implement a separate table or category primitive.
The directory variant starts expanded and exposes the same shared disclosure controls with its compact sticky section styling. Data-driven bodies/categories virtualize automatically; use the [bounded rendering contract](https://github.com/Midwess/compallm/wiki/Portal-rendering) for growing collections and editable rows.

Shared code blocks use a lazily loaded Shiki core instance with the JavaScript
engine and explicit language imports. TypeScript uses its bundled grammar;
Cedar uses the official Apache-licensed grammar from cedar-policy/vscode-cedar.
Language and theme modules are reused across blocks. Token content renders as
escaped React text, and a pending or unavailable highlighter retains readable
plain source. Native source editing keeps the caller's string canonical;
highlighting never parses authorization semantics or replaces the draft.
The official Cedar WASM parser still owns preview policy parsing. Code appearance
preferences affect the shared preview and source editor through consumer values.

## Component API conventions

The library owns public prop contracts. Base UI remains an internal interaction
implementation; its prop types and render API are not exposed by shared wrappers.
Radix-inspired names describe composition without requiring a Radix dependency.

Overlay and disclosure state uses open/defaultOpen/onOpenChange. Composite
selection uses value/defaultValue/onValueChange. Defaults initialize local state
once; controlled state remains caller-owned. Native inputs retain their native
change events, reset behavior, and Form registration. Named fields report to Form
without duplicating its drafts in component state.

Behavior triggers, menu actions, dialog close controls, and Button support asChild
for one compatible element. The child must forward props and its React 19 ref.
Composition adds no wrapper element. Child handlers run first; preventDefault
cancels the wrapper action. Disabled restrictions cannot be overridden by child
props. Classes merge through the shared Tailwind utility; child classes and styles
retain precedence. With
asChild, the child supplies appearance; without it, the shared control retains
its standard visual defaults. Native fields and structural table parts preserve
their required elements.

Composable parts forward refs to their interactive or named content element. Internal,
consumer, and Form refs compose with cleanup. State attributes describe actual
state where exposed; they do not establish authorization. Controllers, scoped
contexts, Zustand subscriptions, and React Hook Form retain their responsibilities.

## Permission consumers

`usePermission` accepts action names, a resource type/identity, optional
relationship identities, and all/any matching (all by default). It returns the
selected decision status and allowed/disabled flags. `usePermissionChecks`
supports lists with different resource/context checks.

`PermissionRequest` wraps the hook for use at the point of rendering. Its required
function child receives an `allowed` boolean and runs for both allowed and
restricted decisions. The caller chooses visibility, disabled controls, explanations,
and fallback content. The wrapper adds no DOM and has no presentation-mode props.

```tsx
<PermissionRequest actions={['role.create']}>
  {(allowed) => <Button disabled={!allowed || busy}>Create role</Button>}
</PermissionRequest>

<PermissionRequest actions={['role.read']}>
  {(allowed) => allowed ? <RoleList /> : <AccessDenied />}
</PermissionRequest>
```

Existing busy, validation, Owner-role, and unavailable-operation states remain
additional restrictions. Consumers compose `DisabledTooltip` when an explanation
is needed. The function child is a render callback; hooks belong in a component
rendered by that callback.

Portal fetches the complete effective Cedar source and actor entities once when
the workspace starts and parses the source in its Cedar worker. Component checks
evaluate locally without fetching policies. Unevaluated and failed checks remain
restricted. There is no permission-loading UI or retry API; a page reload starts
initialization again. Backend authorization remains authoritative.

Role metadata loading omits cedarSource without role.policy.read. Group loading
omits protected role/member catalogs and relationships without their respective
read decisions. Permission-aware wrappers do not make protected data safe to
fetch or include in props before authorization. Offline stories supply a fixture
controller implementing the same permission interface.

## Component behavior

TextField supports `variant="constant"` for values that are displayed without editing. Constant fields stay outside Form binding, are disabled and removed from keyboard focus, and ignore pointer interaction. Profile email uses this variant.

Form controls expose values, changes, validation, pending state, and disabled state through their public APIs. Preserve native semantics and accessible names. Floating option lists support keyboard selection, dismissal, and focus restoration without changing the surrounding document flow.

Provider SVG assets are packaged locally with source attribution. Brand components
preserve artwork proportions and do not fetch logos at runtime. Avatar controls
report file selections to their consumer, which owns upload and persistence.
Ordered key/value editors preserve row identities while reordering and report
only completed entries. Effort mapping controls report named level values and
keep selection and editing focus local. Field help is supplied through a reusable
`FieldHelp` control that exposes an accessible name and contextual explanation
on hover or keyboard focus; Escape dismisses it without changing form values.

Shared styles and assets are packaged with the library. Import only required Phosphor SVG components; avoid a runtime registry that bundles the entire icon catalog. Decorative icons are hidden from assistive technology; icon-only actions have accessible names.

Interface palettes define runtime semantic colors and shadow parameters in
`libs/storybook/src/styles/themes/`. The shared `theme.css` maps those properties
to Tailwind utilities. The root `data-theme` selects the palette; shadow colors,
opacities, and control highlights belong to that palette rather than a separate
appearance override. Components use the shared action, control, menu, and floating
shadow utilities. Error backgrounds and their foregrounds have separate tokens
from status text. Scrollbars and effort gradients consume runtime palette tokens.
Code appearance retains its independent theme preference. The Foundations theme
balance story previews the same controls and surfaces under each palette without
application services.

The shared stylesheet imports one global native-scrollbar stylesheet. It covers
page content, tables, menus, dialogs, and other scroll containers in the consumer
application. Standards-based properties provide the fallback; WebKit
pseudo-elements handle Safari and Blink, with platform-property precedence
handled explicitly. The document, page panels, sidebars, menus, and dialogs
suppress browser overscroll effects at their scroll boundaries. Ordinary nested
content retains scroll chaining so wheel input over tables and other sections
can scroll the enclosing page. One `ScrollMotion` host per application installs
shared vertical wheel handling, choosing the nearest container that can scroll.
It applies most of the requested movement immediately and settles the remainder
through the shared Motion preset. Repeated input accumulates without losing
distance; reversing direction, keyboard input, touch, and scrollbar dragging
interrupt inertia. Touch gestures, horizontal wheel input, and browser zoom keep
native behavior. Reduced motion disables wheel smoothing; native smooth
scrolling applies to keyboard and programmatic scrolling only when the system
allows motion. Motion follows the browser's frame clock without a fixed frame
rate or continuous idle loop. Forced-colors mode retains system contrast. This shared
browser integration uses concrete CSS rather than per-component utilities.

See [authentication page callbacks](https://github.com/Midwess/compallm/wiki/Login-interface).

## Page progress

`PageProgress` accepts an `active` Boolean supplied by its consumer. The consumer owns
request counting; the library owns immediate visibility, a minimum visible time of
500ms, completion, and fade behavior through `@bprogress/core`. The component uses
the documented custom-template and parent options to retain shared Tailwind styling.
It starts once per loading cycle, advances smoothly toward 90% over 500ms, and calls
`done()` after the final request settles and the minimum time elapses. A new request
cancels any pending completion timer. It exposes an indeterminate progressbar while
active and respects reduced motion. Portal connects it to the
shared GraphQL client; Storybook supplies local request simulations.

## Notifications

`Toast` presents info, error, warning, success, or loading messages. It accepts a required `message`, an optional `title`, and an optional `action` containing a `label` and `onClick` callback. Both the Dismiss button and close icon call `onDismiss`; the action invokes its supplied callback. Consumers own visibility, timing, queueing, deduplication, and recovery actions. Toasts do not retry requests or perform navigation themselves. All non-error messages use polite status announcements; errors use an alert. Notifications do not take focus when mounted. Loading uses the shared motion helper and respects reduced motion. The Portal notification helper currently exposes info, error, and warning notifications; success and loading are available to library consumers.

Keep field-specific validation inline. Use toasts for operation-level feedback with safe, actionable messages; never display raw exceptions, credentials, or provider payloads. The shared `RichMessage` sanitizes API-provided inline markup and safe links using DOMPurify before rendering; it never executes message HTML. Authentication form errors and toast messages share this renderer. The portal uses Sonner to host the shared toast UI. Controllers report operation failures through a shared notification function. It displays the API response’s `message` unchanged, uses a safe generic message for unexpected failures, and ignores cancelled requests. Authentication API failures use error toasts with the safe server wording preserved. Generated local validation issues remain inline; failures are not duplicated in a page banner.

## Sidebar composition

The library exports `Sidebar`, `SidebarHeader`, `SidebarSection`, `SidebarFolder`, and `SidebarItem`. Consumers compose workspace identity, grouped destinations, and nested model links from these primitives. Sections and folders use native disclosure elements, keeping their state independent. Disclosure behavior respects reduced-motion preferences. Consumers supply selected links, destination URLs, and workspace/search/create callbacks. The workspace header opens a dismissible options menu with a Settings action supplied by the consumer. Selecting Settings closes the menu and invokes its callback; the library does not choose an application route. Optional navigation callbacks integrate with client routers while modified clicks retain browser behavior.

Sidebar labels do not allow text selection. Inputs, textareas, and editable
content inside the sidebar retain selection for editing.

Storybook supplies fictional providers, models, and conversations. The sidebar does not fetch data, infer permissions, or register application routes. Main-page and portal integration remain separate.

## Main-page composition

`MainPage` provides the application shell with a caller-supplied `sidebar` slot and `children` for feature content. The shell owns viewport containment; sidebar navigation and main content scroll independently. Feature content supplies its own headings and data. The component does not instantiate controllers, register routes, or load workspace data. Consumers own any page controller and context.

Main and settings shells use the dynamic viewport height and matching content
panel bounds. Each panel owns its content scrolling.

Import the shell through `@compallm/storybook/pages/main`. Storybook demonstrates the empty shell and content scrolling with local sidebar fixtures. Portal routing remains unchanged by this component.

The workspace menu offers Settings, organization switching, and Sign out. Sign out closes the menu and invokes the consumer callback; session termination belongs to the consumer. Consumers supply organization IDs, names, the active ID, and a selection callback. The workspace menu uses the shared `Popup` tree. The organization submenu opens on hover or keyboard activation; selecting an organization closes both menus and invokes the consumer callback. Selecting Settings or Sign out dismisses the entire tree. Navigation unmounts its portaled content immediately, so no workspace menu or organization submenu remains on the destination page. Selection does not itself change authorization or persist a session.

## Animation ownership

The component library uses Motion for interactive feedback, overlays, disclosure,
reordering, and the role editor's Visual/Cedar mode switch. The internal
`src/components/motion.tsx` module owns transition presets and reduced-motion
handling. Adjust timing, easing, movement, and scale there; components work
without a consumer provider. Tailwind continues to define visual states.

Native inputs retain checked state, form submission, and reset behavior. Native
`details`, dialogs, and popovers retain their disclosure, positioning, and focus
contracts. Sidebar sections and folders share expansion and collapse behavior,
including nested folders and add actions that expand a folder. Collapsing content
becomes inert immediately; animation completion hides it. Reversing a disclosure
stops the previous transition before starting the next one.

Overlay dismissal closes the native element immediately. A temporary inert,
accessibility-hidden visual snapshot completes its exit without retaining focus
or accepting input. Reopening an existing overlay cancels its previous visual
exit. Popup menus use the shared Motion entrance preset and dismiss immediately,
without creating visual snapshots or waiting for animation completion. Closed
popup content becomes inert and accessibility-hidden while its exit runs.

Dialog content retains a stable composed ref across renders, so updating its
children does not restart the native modal or overlay lifecycle. Exit snapshots
require a connected source and are appended to a connected parent. Notification
hosts own toast placement and entrance/exit animation; the shared Toast supplies
its content and dismiss action.

The Visual/Cedar switch shares the panel preset for its selection indicator and
editor panels. The outgoing panel becomes inert immediately. Policy source,
parsing results, and the rule blocking Visual mode while Cedar is invalid or
parsing remain controller responsibilities.

When reduced motion is requested, state changes are immediate and loading
indicators remain visible without spinning. Storybook previews include nested
disclosure/add actions and controlled selection with native form reset.

## Page headers

Compose page headers as `<PageHeader><Title>…</Title><Functions>…</Functions></PageHeader>`. The header owns the page heading and caller-provided actions. `Title` supplies heading semantics; `Functions` groups the actions. No header component creates controllers or invokes navigation automatically.

## Settings page contract

Settings page compositions use one consumer-owned settings controller through
`SettingsControllerContext`, defined in the library's public context module.
Its subscription snapshot combines workflow and shared entity state with Form-owned
preference, account, organization, group, and role values. Editable values live in
React Hook Form; the underlying Zustand workflow store does not retain another draft copy.
Components subscribe to the values they display. Named editing controls report to
their nearest Form; navigation and unrelated actions continue to use controllers. The settings page does not create its own controller.

Storybook supplies an in-memory controller and fictional fixtures for personal,
account, organization, permission, usage, and audit settings. Preview actions
change only that store. They do not authenticate users, invoke WebAuthn, authorize
applications, create real credentials, remove persisted members, or write usage.
Empty reporting states preserve unknown measurements rather than inventing totals.
Portal supplies production controllers for role and group creation, detail, editing,
and deletion. The group controller owns paged member options and role catalogs,
while settings owns lightweight sidebar summaries. Reporting integrations remain pending.

Role drafts keep Cedar source canonical across editing modes. Browser parsing is
an injected controller capability; the preview uses the official Cedar WASM parser.
The visual projection exposes recognized action statements and retains other
expressions as source. Unsupported source is never silently replaced by checkbox
output. Syntax errors and save failures retain drafts; invalid or stale projections
cannot publish grants. The server remains responsible for schema validation,
organization scope, delegation, and authorization before accepting production writes.
See [Cedar policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring).

Consumers supply permission-catalog entries with action identity, category,
description, resource boundary, and access classification. Catalog searches,
filters, and category disclosure do not mutate policy source. Category changes
call one controller operation with the explicitly matched editable action IDs
and desired grant state; advanced statements and hidden selections survive.
Single-action changes follow the same source-preservation rules. First-release
model viewing and invocation cover all models in the active organization;
the settings controller does not expose per-model grant selection. The proposed
[capability catalog](https://github.com/Midwess/compallm/wiki/Authorization-capability-catalog)
does not establish built-in grants or replace server security checks.

Role and group creation and record selection use the sidebar destinations; there
are no separate list or view-only detail destinations. Create and edit use the
same respective editor. Cancelling creation returns to general settings. Deleting a role or group opens
the blank settings destination. Group Form values retain member and role selections independently
of their respective searches. The sidebar add action creates an empty persisted group and opens its editor.
Metadata commits on blur or Enter; member and role selections submit deltas on change.
The shared Form coordinator owns validation, queues, retries, and response reconciliation. Searching one set cannot clear its hidden selections or change
the other search. Server authority and delegation remain production-controller
and backend responsibilities.

Role detail includes a Danger section with a delete confirmation. The consumer
submits the deletion, retains the dialog on failure, and removes the role from the
sidebar and navigates to `settings/blank` after success. Roles assigned to a member or
group must be unassigned before deletion; Core enforces this under its write lock.

Settings API operation failures appear in error toasts, including name conflicts.
The settings page does not render a top-of-page API error banner. Field validation
and Cedar parser diagnostics retain their contextual displays. Portal uses the
shared notification host; offline settings previews render the same Toast component.

The shared API error notification offers a Retry action when the caller supplies
a retry operation. Role metadata and policy save failures retain the draft; retries
use the latest draft only while the same role remains open. Failed retries show a
new notification.

Role detail reads the server-provided Owner marker. Name, description, policy
edits, formatting and deletion are disabled for the Owner role; their controls
provide an explanation on hover and keyboard focus. Policy inspection and copying
remain available.


## Optional onboarding previews

`@compallm/storybook/pages/onboarding` exports OnboardingPage and its controller contracts. The consumer supplies OnboardingControllerContext from the public context module. Controllers own confirmed profile data, the current step, optional organization introduction content, save operations, and navigation. Shared Form owns editable profile, work-type, appearance, and photo values. Profile validation uses the generated UserProfileUpdateInput rules; the work-type answer has no permission effect.

Storybook provides offline new-account and invited-member flows, personal setup, appearance selection, organization introduction, ready states, failed-save recovery, and long-content examples. Existing users joining an organization skip personal setup. Save failures retain field values and allow explicit retry. Only the work-type question offers a non-disclosure action; other steps begin with current defaults and proceed through Continue. Preview saves change only in-memory data; photo object URLs are released when the preview ends. External team resources use ordinary links supplied by the consumer.

Portal mounts OnboardingDialog after authentication with the shared Dialog parts and a transparent backdrop. Account creation, default personal organizations, invitation acceptance, membership grants, and session selection retain their existing behavior. Dismissal leaves workspace access available. The Portal controller persists progress and records presentation per sign-in session. Organization settings supplies an independent saved-state preview using the same OnboardingPage and an in-memory OnboardingPreviewController. Preview profile, work, appearance, navigation, and completion actions cannot call production APIs.


The onboarding preview confirms username and avatar first, then the existing personal workspace name on a separate step. Invited users do not rename the inviting organization. The work-type input uses the shared single-choice Select; Other reveals a free-text answer. The shared Avatar fallback uses the username’s first letter and a deterministic theme-derived color. Production profile and organization updates use the existing APIs.

The final onboarding state uses a brief content-scoped celebration through the shared motion module. It lazy-loads `@tsparticles/confetti`, derives particle colors from the active theme, skips animation for reduced motion, and destroys the particle container after the bounded burst or on unmount. The decoration cannot intercept pointer input and performs no account, membership, or navigation operations.
