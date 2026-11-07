![Tree beneath a starry night sky](https://raw.githubusercontent.com/wiki/Midwess/compallm/assets/wallpaper-tree-night-2786c94e7037.jpg)

# Portal architecture

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal)

The portal is a React application built with Vite. Axum serves it and the API from one origin, proxying Vite in development and serving built assets in production. API calls use relative URLs.

The Rust build profile selects frontend serving. Debug builds (`cargo run -p compallm-api -- start`) generate shared contracts and start Vite with hot reload behind Axum on internal port `41868`. Release builds (`cargo run -r -p compallm-api -- start`) serve prebuilt files from `portal/dist` without starting Vite; build those assets before release startup. No application Cargo feature is needed to enable development mode. This selection is independent of the server runtime environment. The profile-based selection is planned for implementation.

## UI library boundary

`libs/storybook/` owns reusable React components, page compositions, fonts, and compiled styles. It publishes ESM JavaScript, TypeScript declarations, and stylesheet exports. React and React DOM are peer dependencies. The portal links `@compallm/storybook` through the npm file dependency `file:../libs/storybook` and consumes its public package exports. Vite development selects the `compallm-source` condition for source updates; production selects the compiled exports. Build the library with `npm --prefix libs/storybook run build` before production bundling or checking its published declarations. React and React DOM resolve from the portal in Vite to keep one runtime across the local link. The library does not import portal source.

Storybook renders the same implementations with sample data and caller-supplied handlers. Previews run without Rust, PostgreSQL, authentication, or generated API clients. Library packaging, previews, and portal email authentication integration are implemented.

API contract generation exports OpenAPI and refreshes the TypeScript client,
including descriptions in JSDoc. Shared input contracts generate runtime validators
in the standalone `@compallm/contract` package under `libs/contract`. Portal and
the component library consume the same package; neither imports the other’s source.
Rust Validify rules own input constraints. A contract macro exports supported rules
into OpenAPI without repeating validation constraints in schema attributes.
Custom rules require explicit export support; unsupported rules fail generation.
See [shared input validation](https://github.com/Midwess/compallm/wiki/Portal-validation). Public API-guide rendering is opt-in through
the generator's `--docs-output` directory for subsequent Wiki publication.
Ordinary generation and frontend development startup do not write documentation
into the application repository. Documentation lives in the Compallm Wiki;
this repository has no documentation-site build or deployment.

The portal renders the library signup page at `/` and signin page at `/login`. A portal-owned controller calls the generated email authentication client using cookie delivery; credentials remain in HttpOnly cookies. After signup or signin confirmation, the portal requests `GET /api/auth/me`, stores its response in the root auth controller, and soft-navigates to `/:organizationName/chat` only after that succeeds. React Router Data Mode lazy-loads signup, signin, and the protected organization/chat routes. Vite splits those imports into route chunks; shared authentication code is reused. Internal account links navigate without reloading the document. Unknown routes show a not-found page. A shared route boundary handles loading failures, and pending navigation is announced while the current page remains visible. Direct visits still load the application HTML through the Axum frontend fallback. `npm run lint` applies ESLint fixes and Prettier formatting; `npm run lint:check` validates without editing. Generated API contracts are excluded from linting and formatting.

## Application integration

The portal owns routing, authenticated requests, and application state. The library’s public `AuthControllerContext` wraps the application once at the root with one stable controller. Its interface exposes current-user state, identity checks, and authentication-form actions. All portal pages and library components consume this same context; signup and signin add no providers. The library supplies a vanilla Zustand store factory with default state and optional initial overrides. Individual UI parts subscribe to the state values they display. UI events call controller methods, which update the store. Preview controllers do not send mail, persist credentials, or call provider APIs. The portal's single root `AuthController` owns current-user state and implements both authentication-page contracts. Entering signup or signin resets only its form state.

Organization membership and backend authorization determine access to workspace resources. Component state and navigation do not establish permission.

Portal logic uses `lodash-es` for shared object checks and collection lookups,
with direct function imports to avoid loading the library's barrel. Keep
native operations where they are simpler or preserve validation semantics,
including ASCII-only email normalization, exact OTP validation, and abort
signals. Dependency use is a readability choice; performance claims require
measurement of the relevant behavior and production bundle.

See [component architecture](https://github.com/Midwess/compallm/wiki/Portal-components), [provider configuration](https://github.com/Midwess/compallm/wiki/Portal-add-provider).

## Error notifications

A single Sonner host is mounted outside the router, so notifications survive navigation and route errors. Custom notifications render the library `Toast`; controllers choose contextual inline feedback or the shared notification function. Login/signup form errors remain inline. API JSON `message` wording is preserved; an allowlisted, sanitized renderer supports links and basic inline formatting. Missing or malformed messages use a generic fallback; aborts and stale controller responses are silent. Repeated identical messages share one notification ID. Info, error, and warning notifications automatically close after 15 seconds and can be dismissed earlier. Field validation stays inline. No server error payload change is required.

## Session and workspace state

The root authentication controller keeps current-user state in memory and restores
it through `/api/auth/me`. Guest and organization routes recheck the session;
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
