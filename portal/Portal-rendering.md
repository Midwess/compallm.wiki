# Bounded collection rendering

[Home](https://github.com/Midwess/compallm/wiki/Home) → [Portal](https://github.com/Midwess/compallm/wiki/Portal) → Bounded collection rendering

## Responsibilities

A growing collection keeps confirmed data in its feature controller while the shared component bounds mounted rows. PostgreSQL/GraphQL filtering, authorization, cursors, cancellation, and response reconciliation remain controller responsibilities. Virtualization changes presentation, not data ownership or permissions.

Table.Body and Table.Category accept items, getKey, and a row-render function. They virtualize automatically through TanStack Virtual. Static child composition remains suitable for a few explicitly authored rows. List.Root/List.Items use the same collection engine. ProjectTable accepts the same data-driven input. Features do not create independent virtualizers or scroll observers. The optional paging descriptor is also exposed as CollectionPaging; Table.LoadMore and List.LoadMore provide the shared accessible continuation/retry actions.

Each root owns one CollectionViewport coordinator. It resolves the nearest vertical scroll owner, falling back to the document; scrollElement can override unusual layouts. It shares scroll/viewport observation and section accessibility metadata across bodies. Each section uses TanStack measurements within that shared coordinate system. Categories retain their native table header, spacing, sticky styling, and collapse controls. Existing columns, responsive visibility, and cell gutters remain unchanged.

## Work and scroll bounds

The virtual range contains visible rows, two overscan rows on each side, and explicitly retained interaction rows. ResizeObserver measures row heights; stable record identities preserve measurements. Spacer rows preserve total height without constructing offscreen controls. Browser scroll anchoring is disabled only while the coordinator owns the scroll region, preventing it from competing with virtualizer measurement adjustments. Category positions use normal layout coordinates rather than sticky screen positions.

Newly visible rows mount in batches of at most three. Shared yieldToBrowser uses scheduler.yield(), loading scheduler-polyfill only when needed in a browser. processInSlices applies a four-millisecond deadline to application-owned processing and checks cancellation between items and yields. Obsolete reveals are cancelled. These budgets do not interrupt a single React commit or guarantee frame deadlines; simplify an expensive row or defer its controls when necessary.

The existing ScrollMotion behavior remains active. The collection adds no vertical scroll container. Page/document and explicitly bounded element scrolling are supported. Measurement corrections use instant scroll writes so the global smooth-scroll style cannot animate internal offsets. The shared offset observer reports native scroll events synchronously to keep measurements current. Appending preserves the viewport; replacement search/filter/order data resets through the controller's authoritative result. Closed categories unmount their data rows.

Confirmed record updates replace only the affected object. Workflow selectors preserve unchanged references, and stable row renderers allow memoized row content to skip unrelated updates. Editing a member role reconciles its mutation result without reloading the directory or resetting its cursor.

## Editing and keyboard lifetime

The feature controller owns CollectionForms for editable row workflows and passes it to Table.Root. Forms are created lazily by useManagedForm inside a collection row. Supply a distinct form key when a row has multiple forms. React Hook Form remains the only draft owner. The registry retains dirty forms and pending operations while controls detach, and evicts unmounted clean forms. Teardown disposes all records and cancels their operations; scrolling never flushes or replays a write.

Shared selects, choice pickers, menus, and dialogs retain their row while open. Focused rows are also retained. Native table and Tab/Shift+Tab behavior remain: crossing a row boundary mounts and focuses the required neighbouring row. Removed focused identities move focus to the labelled collection rather than another resource. A user can scroll away from an open picker without losing its trigger or draft.

Logical loaded row counts and row positions are exposed through native-table ARIA metadata, or list set-size/position metadata. Spacer rows are hidden from assistive technology. Browser Find covers mounted content only; feature/server search provides complete-directory search.

## Paging and failures

The paging contract contains hasMore, loading, error, and onLoadMore. Near the section end, the coordinator requests another page; loading, row reveal, collapsed sections, exhausted connections, and errors suppress automatic requests. A visible Retry loading action handles errors; an accessible Load more action remains available for keyboard users. Controllers still guard duplicate requests and stale results. Members/invitations keep independent cursors and twenty-row GraphQL pages.

## Verification pattern

Use the shared Collections previews for 100/1,000 records, editable drafts, variable heights, categories, and document scrolling. Measure the same loading/scroll interaction before and after changes, keeping the progress indicator unchanged. Review longest main-thread task, time in tasks above 50ms, frame gaps, React render/commit duration, mounted rows, and worker messages. Target no collection-attributable task above 50ms and incremental render p95 at or below 5ms; record attribution when targets fail.

Consumer tests cover registry lifetime, cancellation, and controller flows. Storybook is verified through lint, types, builds, and manual keyboard, focus, resize, scroll, collapse, edit, and retry inspection. Do not add a Storybook interaction runner. Shared instrumentation belongs in profiling previews, not normal product UI.
