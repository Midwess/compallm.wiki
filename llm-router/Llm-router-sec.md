# SEC execution

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → SEC execution

## Ownership

SEC provides App/plugin registration, typed Resources, processor conversion, lazy stages, and manual execution. It uses hecs for component storage/borrowing and Tokio for async tasks and blocking-worker execution. It has no Core, Router, HTTP, database, provider, replay, Bevy, or Shipyard dependency. Router owns its model, supplied streams, protocol driver, and stage labels.

App stores immutable stage definitions and shared Arc services. execution() snapshots these handles cheaply. Each Execution owns separate hecs-backed Resources, processor instances, Local state, and lazy stage plans. Resources directly holds an Arc<hecs::World> and one dedicated entity whose components are the execution-local resource values. There is no ResourceStore wrapper or TypeId-to-entity index; hecs resolves component types within that entity. Worker invocations share the World handle only during a stage wave. Shared<T> accesses App-owned Arc values; mutable shared services synchronize their own internals. Res and ResMut directly alias hecs::Ref and hecs::RefMut. SEC does not duplicate hecs borrow counters. Missing resources return an I/O error; invalid simultaneous component borrows panic as defined by hecs. The executor serializes declared conflicts. Incorrect manual access or undeclared conflicts are programming errors; a worker panic invalidates that stage. SEC adds no unsafe code.

## Composition and invocation

Plugin::build registers resources and processors with App. Plugins are installed during setup; omitting a plugin omits its registrations from future executions. Runtime plugin removal is not included. Existing execution snapshots are unaffected by later App changes.

Functions, closures, and Processor structs register through add_processors. StageLabel selects a stage; registration never runs one. run_stage executes synchronous work sequentially. run_stage_async executes synchronous and asynchronous work according to dependencies and resource compatibility. Repeating either call reuses that execution's stage state, with no rewind or automatic input restoration. Router plugins/drivers own replay retention and the decision to invoke stages again.

## Async and parallel execution

async_processor wraps async functions. Async arguments are owned resource snapshots (Owned<T> where T: Clone), Shared<T> handles, or ContextWriter. They do not retain a hecs resource borrow across await. Synchronous functions continue using Res, ResMut, Shared, ContextWriter, and Local.

chain/before/after establish completion dependencies. Plans are validated for missing targets and cycles before execution. The async executor runs a bounded wave of ready, compatible processors. App's maximum parallelism is snapshotted per Execution; its default follows available CPU parallelism. Compatible reads may overlap; read/write and write/write conflicts are serialized. Custom Processor structs and ContextWriter access default to exclusive execution. Explicit access declarations can refine custom work; actual borrowing remains checked. Conditions contribute their resource access too.

Synchronous processors execute on Tokio blocking workers; asynchronous processors run as Tokio tasks. Task ownership preserves processor state for later calls. All wave members finish before successful deferred writes are applied in registration order and dependent work starts. After a failure, no subsequent wave starts; already-running siblings may finish and their successful writes are retained. Parallel failure is not rollback. Ordinary ResMut writes and external side effects are never rolled back.

context_writer.rs owns ContextWriter and its invocation-local pending insertion queue. Its short synchronous mutex protects queued writes only; no resource value or await is locked. resources.rs only adapts typed lookup on the dedicated resource entity and retains shared handles and parameter wrappers. ContextWriter insertion is local to a processor invocation. Failure/skip discards only that invocation's pending writes. Conditions evaluate before their processor; false skips that processor, not its dependents. Authorization must return an error or explicitly guard downstream work.

## Cancellation and limits

Canceling an async stage invalidates that stage for reuse; drop the Execution. Async tasks are aborted, while already-running blocking work may finish. Its deferred writes are not applied after cancellation. Network calls and side effects need consumer-owned cancellation/idempotency policies.

The synchronous runner rejects stages containing async processors. Output piping and entity-query exposure are separate future APIs. SEC does not implement a protocol lifecycle, buffering, fallback, persistence, or arbitrary mutation of the hecs World during running processors.
