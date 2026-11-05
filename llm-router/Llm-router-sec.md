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

## Rust example

Use the workspace `sec` crate and Tokio with `rt` and `macros` enabled. This example uses synchronous processors driven by Tokio.

```rust
use sec::prelude::*;
use std::io;

struct MessageReceived;
impl StageLabel for MessageReceived {}

struct Message(String);

fn normalize(mut message: ResMut<Message>) {
    message.0 = message.0.trim().to_owned();
}

fn inspect(message: Res<Message>, mut runs: Local<u32>) {
    *runs += 1;
    println!("run {}: {}", *runs, message.0);
}

struct MessagePlugin;
impl Plugin for MessagePlugin {
    fn build(&self, app: &mut App) {
        app.add_processors(MessageReceived, (normalize, inspect).chain());
    }
}

#[tokio::main(flavor = "current_thread")]
async fn main() -> io::Result<()> {
    let mut app = App::new();
    app.add_plugins(MessagePlugin);

    let mut first = app.execution();
    first.resources_mut().insert(Message(" hello ".into()));
    first.run_stage_async(MessageReceived).await?;
    first.run_stage_async(MessageReceived).await?;

    let mut second = app.execution();
    second.resources_mut().insert(Message(" world ".into()));
    second.run_stage_async(MessageReceived).await?;
    Ok(())
}
```

Output:

```text
run 1: hello
run 2: hello
run 1: world
```

`ResMut<Message>` requests mutable access; `Res<Message>` requests read access. `Local<u32>` is the inspect processor's private counter. No Resource derive is required. `chain()` runs normalize before inspect. Registration does no work until the driver calls `run_stage_async`. The first execution keeps its counter across calls; the second has its own message and counter.

## Register, then invoke

Plugins register functions, closures, or `Processor` structs at setup. Omitting a plugin omits its registrations; runtime removal is unsupported. Direct registration clones prototypes for each execution; `configure_stage` can construct non-Clone structs lazily.

`StageLabel` identifies a stage by Rust type. `run_stage` is sequential; `run_stage_async` supports bounded concurrency. Repeated calls preserve Resources and processor state. Replay storage, input restoration, and stage invocation belong to the consumer's driver.

`chain()`, `before()`, and `after()` define completion dependencies. Missing optional before/after targets have no effect. Access conflicts prevent overlap but do not establish producer/consumer order; use an explicit dependency when one processor needs another's output. `run_if` evaluates before its processor. False skips that processor but releases its dependents; authorization must return an error or guard downstream work explicitly.

## Stage execution workflow

A processor is ready when its dependencies finish. SEC starts compatible work within the parallelism limit. This diagram shows a successful run.

```mermaid
flowchart TB
    Start["Driver calls run_stage_async(label)"] --> Run["Run ready processors<br/>Compatible work can run together"]
    Run --> Finish["A processor finishes<br/>Apply queued resource insertions when safe"]
    Finish --> Done{"All work finished?"}
    Done -->|No| Next["Unblock dependent processors"]
    Next --> Run
    Done -->|Yes| Return["Return to the driver"]
```

Readers of the same Resource may overlap; writers wait. Explicit dependencies determine order.

First use validates the graph and typed access, rejects cycles, and caches the plan. Queued insertions pause new work, drain active processors, then apply in registration order before dependents start. Counters and conflict bitsets track readiness and access.

Conditions contribute resource access too. Custom structs default to running alone unless they declare compatible access; registration cannot override that declaration. Maximum parallelism comes from App and defaults to available CPU parallelism.

## Resource access and failure boundaries

Resources stores values on one entity in `Arc<hecs::World>`. Worker invocations temporarily share this World.

Res/ResMut alias hecs borrow guards; SEC adds no borrow counters or unsafe code. Missing Resources return I/O errors; undeclared conflicting borrows panic and invalidate the stage. `Shared<T>` accesses Arc services, which synchronize their own internals.

`async_processor` accepts owned cloned snapshots (`Owned<T>`), Shared handles, and ContextWriter without retaining component borrows across await. ContextWriter queues invocation-local inserts without immediate exclusive access. Its short mutex protects only the queue. Structural application requires all workers to release the World.

Failure stops new work; running siblings may finish and retain successful writes. Failed/skipped invocations discard their queued inserts. Direct mutations and external effects are not rolled back. Cancellation invalidates the stage: drop the Execution. Async tasks abort; already-running blocking work may finish, but canceled deferred writes are not applied. Consumers own network cancellation and idempotency.

The synchronous runner rejects async processors. SEC has no Core, Router, HTTP, database, or provider dependency. Protocol lifecycle, buffering, fallback, and persistence belong to consumers; entity queries and output piping remain future APIs. See [Router usage](https://github.com/Midwess/compallm/wiki/Llm-router#example-plugin-workflow) for consumer composition.
