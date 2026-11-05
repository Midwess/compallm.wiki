# SEC execution

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → SEC execution

## Pattern and ownership

Configure an `App` once, then create an `Execution` for each independent job. In Router, one job is one TCP connection.

| Name | What it does |
| --- | --- |
| App | Holds processor registrations and shared services. |
| Execution | Holds one job's Resources and processor state. |
| Stage | A named group of processors, such as HeaderReceived. |
| Processor | A function or struct that performs one piece of work. |
| Resource | A typed value requested by a processor's parameters. |

SEC applies the entity-component-system (ECS) pattern: each Execution has one hecs entity, its resource values are components, and processors perform the system role. hecs stores the values; Tokio runs concurrent work.

`execution()` creates independent state from the App configuration. Later App changes affect only new executions. Each stage is built when first called, then reused within that execution.

```mermaid
flowchart TB
    Plugins["Plugins register processors and services"] --> App["App: configure once"]
    App -->|"execution()"| A["Execution A<br/>Own Resources and processor state"]
    App -->|"execution()"| B["Execution B<br/>Own Resources and processor state"]
```

Both executions refer to the same explicitly shared `Arc` services. Their ordinary Resources, processor fields, and `Local` values remain separate.

Shared services synchronize their own mutable internals.

## Register, then invoke

Plugins install resources and processors during setup. Omitting a plugin omits its registrations; runtime plugin removal is not included. Functions, closures, and `Processor` structs use `add_processors`. Cloneable prototypes produce separate instances per execution; `configure_stage` can construct non-Clone structs lazily.

`StageLabel` identifies a stage by Rust type. Registration never triggers execution. The consumer calls `run_stage(label)` for sequential synchronous work or awaits `run_stage_async(label)` for bounded concurrent work. Repeated calls preserve processor fields, `Local` values, and current Resources. There is no automatic lifecycle, rewind, or input restoration; replay storage and repeated invocation belong to the consumer's driver.

`chain()`, `before()`, and `after()` define completion dependencies. Missing optional before/after targets have no effect. Access conflicts prevent overlap but do not establish producer/consumer order; use an explicit dependency when one processor needs another's output. `run_if` evaluates before its processor. False skips that processor but releases its dependents; authorization must return an error or guard downstream work explicitly.

## Stage execution workflow

The driver chooses when to run a stage. A processor is ready when its dependencies have finished. The scheduler starts it when its resource access is compatible with running work and the parallelism limit allows it.

This diagram shows a successful run. A failure stops new work; already-running processors may finish.

```mermaid
flowchart TB
    Start["Driver calls run_stage_async(label)"] --> Run["Run ready processors<br/>Compatible work can run together"]
    Run --> Finish["A processor finishes<br/>Apply queued resource insertions when safe"]
    Finish --> Done{"All work finished?"}
    Done -->|No| Next["Unblock dependent processors"]
    Next --> Run
    Done -->|Yes| Return["Return to the driver"]
```

For example, two processors reading the same Resource can run together. A processor writing that Resource must wait. Dependencies such as `chain()` determine which runs first.

On first use, SEC builds and validates the stage and caches its plan. Later calls reuse it. Queued insertions pause new work until active processors finish, then apply in registration order before dependent processors start. The internal plan uses dependency counters and conflict bitsets.

Conditions contribute resource access too. Custom structs default to running alone unless they declare compatible access; registration cannot override that declaration. Maximum parallelism comes from App and defaults to available CPU parallelism.

## Resource access and failure boundaries

Resources stores values on one entity in `Arc<hecs::World>`. Worker invocations temporarily share this World.

Synchronous parameters include `Res<T>`, `ResMut<T>`, `Local<T>`, `Shared<T>`, and `ContextWriter`. Res/ResMut alias hecs borrow guards; SEC adds no duplicate borrow counters or unsafe code. Missing resources return I/O errors; undeclared conflicting borrows panic and invalidate the stage.

`async_processor` accepts owned cloned snapshots (`Owned<T>`), Shared handles, and ContextWriter without retaining component borrows across await. ContextWriter queues invocation-local inserts without immediate exclusive access. Its short mutex protects only the queue. Structural application requires all workers to release the World.

Failure stops new work; running siblings may finish and retain successful writes. Failed/skipped invocations discard their queued inserts. Direct mutations and external effects are not rolled back. Cancellation invalidates the stage: drop the Execution. Async tasks abort; already-running blocking work may finish, but canceled deferred writes are not applied. Consumers own network cancellation and idempotency.

The synchronous runner rejects async processors. SEC has no Core, Router, HTTP, database, or provider dependency. Protocol lifecycle, buffering, fallback, and persistence belong to consumers; entity queries and output piping remain future APIs. See [Router usage](https://github.com/Midwess/compallm/wiki/Llm-router#example-plugin-workflow) for consumer composition.
