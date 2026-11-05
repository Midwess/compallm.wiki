# SEC execution

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → SEC execution

## Pattern and ownership

SEC applies the entity-component-system (ECS) pattern to typed processing. Each `Execution` has one hecs entity; its components are execution-local resource values, and processors perform the system role. SEC implements registration, lazy stages, and manual execution using hecs storage and Tokio tasks. It has no Core, Router, HTTP, database, or provider dependency. Entity queries and output piping remain future APIs.

`App` holds immutable stage definitions and shared `Arc` services. `execution()` snapshots their handles and creates independent execution state. Later App changes use copy-on-write and do not affect existing executions. Stages and processors are built only when their label is first invoked, then cached for that execution.

```mermaid
flowchart TD
    Plugin["Plugin::build registers capabilities"] --> App["App: definitions and shared services"]
    Direct["add_processors / configure_stage"] --> App
    App -->|"execution()"| A["Execution A"]
    App -->|"execution()"| B["Execution B"]
    A --> LocalA["Own hecs World and resource entity<br/>Own cached stages, processors, Local state"]
    B --> LocalB["Own hecs World and resource entity<br/>Own cached stages, processors, Local state"]
    App --> Services["Shared Arc service instances"]
    A -. "Shared&lt;T&gt;" .-> Services
    B -. "Shared&lt;T&gt;" .-> Services
```

Resources directly holds `Arc<hecs::World>` and its resource entity. Worker invocations share that World temporarily. hecs resolves component types without a ResourceStore wrapper or a type-to-entity index. Shared services synchronize their own mutable internals; they are outside execution-local borrowing.

## Register, then invoke

Plugins install resources and processors during setup. Omitting a plugin omits its registrations; runtime plugin removal is not included. Functions, closures, and `Processor` structs use `add_processors`. Cloneable prototypes produce separate instances per execution; `configure_stage` can construct non-Clone structs lazily.

`StageLabel` identifies a stage by Rust type. Registration never triggers execution. The consumer calls `run_stage(label)` for sequential synchronous work or awaits `run_stage_async(label)` for bounded concurrent work. Repeated calls preserve processor fields, `Local` values, and current Resources. There is no automatic lifecycle, rewind, or input restoration; replay storage and repeated invocation belong to the consumer's driver.

`chain()`, `before()`, and `after()` define completion dependencies. Missing optional before/after targets have no effect. Access conflicts prevent overlap but do not establish producer/consumer order; use an explicit dependency when one processor needs another's output. `run_if` evaluates before its processor. False skips that processor but releases its dependents; authorization must return an error or guard downstream work explicitly.

## Stage execution workflow

Stage configuration, dependency validation, compiled metadata, reusable run state, and executors are separate. Initialization rejects cycles and incompatible typed parameters before effects. The plan caches dependency counters, dependents, and processor/condition conflict bitsets. Ready, running, and completed sets track each invocation.

This diagram follows a successful asynchronous stage run. The driver chooses the label and when to call it.

```mermaid
flowchart TD
    Call["Driver awaits run_stage_async(label)"] --> Prepare["First call: build, validate, cache plan<br/>Every call: reset run counters and bitsets"]
    Prepare --> Ready["Choose dependency-ready processors<br/>Check running conflicts and parallelism limit"]
    Ready --> Run["Run async tasks or synchronous blocking workers"]
    Run --> Pending{"Successful completion<br/>has queued resource insertions?"}
    Pending -->|No| Release["Mark complete; release eligible dependents"]
    Pending -->|Yes| Barrier["Pause admission; drain active workers<br/>Apply pending inserts in registration order"]
    Barrier --> Release
    Release --> Done{"All processors complete?"}
    Done -->|No| Ready
    Done -->|Yes| Return["Return to driver"]
```

Compatible reads may overlap; read/write and write/write conflicts serialize. Conditions contribute access metadata too. Custom structs default to exclusive access and may declare their own metadata; registration cannot override it. Maximum parallelism is snapshotted from App and defaults to available CPU parallelism. Completed work releases dependents immediately unless structural insertions require the barrier.

## Resource access and failure boundaries

Synchronous parameters include `Res<T>`, `ResMut<T>`, `Local<T>`, `Shared<T>`, and `ContextWriter`. Res/ResMut alias hecs borrow guards; SEC adds no duplicate borrow counters or unsafe code. Missing resources return I/O errors; undeclared conflicting borrows panic and invalidate the stage.

`async_processor` accepts owned cloned snapshots (`Owned<T>`), Shared handles, and ContextWriter without retaining component borrows across await. ContextWriter queues invocation-local inserts without immediate exclusive access. Its short mutex protects only the queue. Structural application requires all workers to release the World.

Failure stops new work; running siblings may finish and retain successful writes. Failed/skipped invocations discard their queued inserts. Direct mutations and external effects are not rolled back. Cancellation invalidates the stage: drop the Execution. Async tasks abort; already-running blocking work may finish, but canceled deferred writes are not applied. Consumers own network cancellation and idempotency.

The synchronous runner rejects async processors. Protocol lifecycle, buffering, fallback, and persistence belong outside SEC. See [Router usage](https://github.com/Midwess/compallm/wiki/Llm-router#example-plugin-workflow) for consumer composition.
