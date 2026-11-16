![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Portal architecture

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal)

The portal is a React application built with Vite. Axum serves it and the API from one origin, proxying Vite in development and serving built assets in production. API calls use relative URLs.

The Rust build profile selects frontend serving. Debug builds (`cargo run -p compallm-api -- start`) start Vite with hot reload behind Axum on internal port `41868`. Release builds (`cargo run -r -p compallm-api -- start`) serve prebuilt files from `portal/dist` without starting Vite; build those assets before release startup. No application Cargo feature is needed to enable development mode. This selection is independent of the server runtime environment.

## UI library boundary

`libs/storybook/` owns reusable React components, page compositions, fonts, and compiled styles. It publishes ESM JavaScript, TypeScript declarations, and stylesheet exports. React and React DOM are peer dependencies. The portal links `@compallm/storybook` through the npm file dependency `file:../libs/storybook` and consumes its public package exports. Vite development selects the `compallm-source` condition for source updates; production selects the compiled exports. Build the library with `npm --prefix libs/storybook run build` before production bundling or checking its published declarations. React and React DOM resolve from the portal in Vite to keep one runtime across the local link. The library does not import portal source.

Storybook renders the same implementations with sample data and caller-supplied handlers. Previews run without a backend process, PostgreSQL, or authentication; forms use generated validators and types without making network calls. Library packaging, previews, and offline authentication previews are implemented; Portal authentication uses the generated GraphQL client.

The [application API](https://github.com/Midwess/compallm/wiki/API-reference) defines the Rust-owned GraphQL schema and implemented single generation command. Genql supplies all API types; Rust input definitions supply shared Zod validation in `@compallm/contract`. Shared Form components own editable React Hook Form values and compose generated validation without retaining API snapshots. Authentication network integration is implemented; provider operations remain pending.

The portal renders signup and signin pages with a GraphQL controller. No authentication operation reports simulated success. React Router Data Mode lazy-loads signup, signin, and the protected organization/chat routes. Vite splits those imports into route chunks; shared authentication code is reused. Internal account links navigate without reloading the document. Unknown routes show a not-found page. A shared route boundary handles loading failures, and pending navigation is announced while the current page remains visible. Direct visits still load the application HTML through the Axum frontend fallback. `npm run lint` applies ESLint fixes and Prettier formatting; `npm run lint:check` validates without editing. Shared generated contracts and form behavior are checked independently.

## Application integration

The portal owns routing, authenticated requests, and application state. The library’s public `AuthControllerContext` wraps the application once at the root with one stable controller. Its interface exposes current-user state, identity checks, and authentication-form actions. All portal pages and library components consume this same context; signup and signin add no providers. The library supplies a vanilla Zustand store factory with default state and optional initial overrides. Individual UI parts subscribe to the state values they display. Named editing controls update their nearest Form. Form submits snapshots to controller operations, while controller subscription snapshots expose Form values alongside workflow state. Preview controllers do not send mail, persist credentials, or call provider APIs. The portal's single root `AuthController` owns current-user state and implements both authentication-page contracts. Entering signup or signin resets only its form state.

Organization membership and backend authorization determine access to workspace resources. Component state and navigation do not establish permission.

Portal logic uses `lodash-es` for shared object checks and collection lookups,
with direct function imports to avoid loading the library's barrel. Keep
native operations where they are simpler or preserve validation semantics,
including ASCII-only email normalization, exact OTP validation, and abort
signals. Dependency use is a readability choice; performance claims require
measurement of the relevant behavior and production bundle.

See [Form ownership and submission](https://github.com/Midwess/compallm/wiki/Portal-form), [component architecture](https://github.com/Midwess/compallm/wiki/Portal-components), [provider configuration](https://github.com/Midwess/compallm/wiki/Portal-add-provider).

## Request progress

Every query and mutation using the shared `graphql()` client participates in one
request-activity counter. The Genql custom fetcher parses each response once, applies safe HTTP/GraphQL error handling to the parsed envelope, and returns that envelope to Genql. It increments the counter before sending and releases
it in `finally` after response inspection, including HTTP errors, GraphQL errors,
network failures, and cancellation. Individual operations need no progress code.

A single `RequestProgress` host outside the router subscribes to whether any requests
remain pending. The library `PageProgress` component appears immediately and remains
visible for at least 500ms, including for fast requests. It advances gently while work
remains, then completes and fades after the last request settles and the minimum
visible time has elapsed. New requests during that interval keep the bar active.
BProgress owns the progress animation and completion lifecycle. The shared component
uses one host, cancels stale completion timers when requests resume, and respects
reduced motion. Errors and cancellations complete the bar through the same path as
success; error feedback remains separate. The bar indicates activity rather than measured completion;
local form and button pending states retain responsibility for their own interactions.
Requests that bypass the shared GraphQL client do not participate automatically.

## Error notifications

A single Sonner host is mounted outside the router, so notifications survive navigation and route errors. Custom notifications render the library `Toast`; controllers choose contextual inline feedback or the shared notification function. Login/signup API failures use toasts; generated field validation remains inline. API JSON `message` wording is preserved; an allowlisted, sanitized renderer supports links and basic inline formatting. Missing or malformed messages use a generic fallback; aborts and stale controller responses are silent. Repeated identical messages share one notification ID. Info, error, and warning notifications automatically close after 15 seconds and can be dismissed earlier. Field validation stays inline. No server error payload change is required.

## Session and workspace state

Session restoration uses Query.session and preserves protected-route access boundaries.

The root authentication controller keeps current-user state in memory and restores
it through the authenticated identity query. Guest and organization routes recheck the session;
401 redirects to signin, while network failures remain recoverable errors.
Organization names in routes are encoded path segments derived from the verified
identity. A shared organization controller owns workspace state across child routes.
See [session integration](https://github.com/Midwess/compallm/wiki/Portal-session)
for session ownership and restoration.

## URL state and controller dependencies

The [URL-state architecture](https://github.com/Midwess/compallm/wiki/Portal-url-state) defines one root URL controller over
React Router and explicit constructor injection. Components pass existing URL,
auth, or organization instances only to controllers that need them; no controller
uses a `.parent` property or ancestor lookup. The provider creation workflow uses
explicit chooser/configuration paths and restores non-secret fields, configured
models, searches, and model-dialog drafts from query parameters. Credentials
remain memory-only. Saved-provider backend loading and large server-stored
drafts remain planned.

## Cedar worker

main.tsx starts the Portal-owned Cedar module worker at application bootstrap.
The worker initializes Cedar WASM once and owns role-policy parsing, projection,
normalization, formatting, and visual action transformations. A typed request/reply
client correlates messages and supports cancellation and restart after failure.
Controllers retain source snapshots, form ownership, edit debounce, and stale-result
guards. Permission checks queued in the same turn are deduplicated into one worker evaluation and publish one result snapshot. Missing entries remain restricted while pending. Changed authority/facts invalidate contextual results, and callers await checks against the latest facts before effects. Member rows reuse stable confirmed objects during page append; table column context stays stable when its values are unchanged. The directory reveals fetched rows in batches of three and yields between batches with scheduler.yield(), falling back to a cancellable timer. Presentation tracks row identities rather than array references. New searches and unmounts cancel pending reveals, and scroll loading pauses until the current rows finish revealing. GraphQL page size remains 20; confirmed controller data stays complete. Member role/group pickers defer option-specific permission checks and option content until opening. Their triggers retain selected values, and controller/Core checks still authorize every submitted change. The worker has no access to browser credentials or application services.
Vite excludes the Cedar WASM package from dependency prebundling so its browser
module and WASM asset resolve together in development. The Portal dev server uses
a separate dependency cache from consumer test servers, preventing test startup
from invalidating live browser module URLs. Production builds bundle the
worker and its WASM asset through Vite.
See [policy authoring](https://github.com/Midwess/compallm/wiki/Authorization-policy-authoring#portal-worker-execution)
for lifecycle and draft-integrity behavior.

## Invitations and member directory

The public `/invitation` route bypasses signed-in redirects and uses its own controller with the shared component-library page. It reads only safe cookie-backed context, shows the fixed email and expiry, and waits for Continue before requesting OTP. After OTP issuance, `/invitation?step=code` preserves code entry across reloads without requesting another email. The parameter carries presentation state only; confirmation still requires independently verified invitation and OTP cookies. The existing email signup/signin operations verify and consume the invitation. A successful confirmation refreshes root identity and opens the invited organization. Retrying identity loading after confirmed acceptance does not submit the code again. Invalid links, wrong codes, and recoverable failures retain explicit feedback; tokens stay out of URL state and browser storage after exchange.

Members settings loads persisted server-filtered, ordered directory pages, 20 at a time, and appends them as the user scrolls near the section end. The settings controller starts the member controller when Members opens and cancels requests when the user leaves. Failed page reads retain confirmed rows and the last successful cursor; obsolete reads and late results cannot replace current rows. Search submits on Enter; the controller retains submitted search separately from text being edited. Role filtering includes direct and group-inherited roles before pagination and preserves the last submitted search. Changing a role resets paging. Loaded-row counts remain labelled as shown rows until the connection is complete. The member query requests the verified caller first before pagination; a “This is you” marker identifies that row. Unexpired pending invitations appear in the first section; the section is omitted when none remain. Invitation create/list/resend/revoke use permission render props and the same controller/Zustand ownership. The Invite trigger and its form both require member.invite. Revocation removes the confirmed row immediately; reads retain confirmed rows on recoverable failure. New copy links remain memory-only, including when mail admission fails. Member and invitation sections start expanded with independent disclosure controls. The shared table category owns accessible disclosure and motion. Scroll loading uses react-infinite-scroll-hook with the settings page scroll container as its observer root; the directory itself has no nested scroll region. Each connection has its own stable end sentinel and confirmed cursor. Loading, collapsed sections, exhausted connections, and errors disable automatic requests; errors require an explicit retry. Controllers guard concurrent loads, cancel obsolete reads, and deduplicate appended identities. The member dropdown persists one required direct-role selection through roleAssign. Group selections use groupUpdate member deltas. The group catalog reads assigned role IDs and publishes them as Cedar resource facts before displaying assignment choices. Member facts come from the directory’s effective roles and joined groups; missing ancestry keeps contextual actions restricted. If facts change while a permission evaluation is pending, the caller waits for a result against the latest facts before deciding whether to submit. This repeats only local permission evaluation, never a write. Failed writes retain editable drafts; uncertain writes are not replayed. Member removal remains unavailable. See [membership administration](https://github.com/Midwess/compallm/wiki/Organization-members).

Member role catalogs use includeUnseen’s default false. Direct Owners see all roles; other actors do not see Owner in the sidebar or assignment options. Features that need hidden role metadata must opt in explicitly. The complete active Owner identities and current actor ownership are read from Organization.ownerMemberIds and Me.organizationOwner. Ownership changes for other members require confirmation. A member cannot edit their own role, and the last Owner’s role is not editable. Owner is not offered for new group assignments. The current member’s direct role has no editing control.

Members keep one role in Form and confirmed workflow state. The role dropdown has no empty selection. Groups remain a multi-select collection with explicit groupUpdate deltas. Confirmed deltas update the member’s local ancestry facts, and retry after a partial failure submits only outstanding differences. Owner is excluded from group assignment options for every actor. GraphQL Member.role and the generated contracts carry the same single-role shape as the Core entity; permission facts keep effective role identities separately for Cedar.

## Onboarding

The organization route owns a cancellable OnboardingController and supplies OnboardingControllerContext to the shared page and settings. It loads the current user's context, profile, and work answer together. Presentation is recorded by a separate mutation before the panel opens. Automatic display checks backend completion on each load. Only an explicit Close defers unfinished onboarding for twelve hours: Portal stores a deadline in localStorage scoped to the user and organization. Reloads honor that deadline, and its expiry triggers another completion check. Completed responses and successful completion clear the local deadline. Manual reopening bypasses deferral. Backend session presentation history does not suppress these reminders. The first automatic presentation for personal or invited-new signup covers the workspace with an opaque theme-background backdrop. Later reminders and manual reopening use the transparent popup backdrop; existing accounts joining an organization use that popup immediately. `hasBeenPresented` comes from persisted presentation history, so reloads do not infer account age from browser state. Confirmed step transitions come from Core; retries never replay authentication or invitation acceptance.

Profile, avatar, workspace name, and appearance use existing APIs. An unchanged generated workspace name is confirmed without submitting a rename. The optional work question writes the `work` analytic profile key; declining to share advances without an analytic write. Settings provides manual reopening and an isolated preview. Confirmed settings and workflow state live in controllers; shared Form owns drafts, queues, and reconciliation. Obsolete reads/writes cannot replace the active account or organization's state.
