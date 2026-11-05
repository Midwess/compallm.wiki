# SEC execution

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → SEC execution

## Pattern and ownership

Configure App once; create an Execution per connection. Named processors/services are consumer examples; health refresh remains planned.

| Name | What it does |
| --- | --- |
| App | Holds processor registrations and shared services. |
| Execution | Holds one job's Resources and processor state. |
| Stage | A named group of processors, such as HeaderReceived. |
| Processor | A function or struct that performs one piece of work. |
| Resource | A typed value requested by a processor's parameters. |

In ECS terms, each Execution has one hecs entity, Resources are components, and processors are systems. Tokio drives concurrent work.

Admission snapshots App definitions. Stages are built on first use and reused. App changes affect only future executions.

```mermaid
flowchart TB
    subgraph Router["Router for one facing Model"]
        Plugins["Plugins register capabilities<br/>Authorization, selection, mapping, usage"]
        App["SEC App<br/>Shared stage definitions; lazy stage construction"]
        Shared["Shared handles<br/>Arc Model, ProviderPool, AuthService"]
        Health["RefreshProviderHealth: planned<br/>Update availability outside connections"]
        Plugins --> App
        Plugins --> Shared
        Health -.-> Shared
    end
    App -->|"on_connection(stream A)"| A
    App -->|"on_connection(stream B)"| B
    subgraph A["Connection A / Execution A"]
        ResourcesA["Own hecs World and resource entity<br/>RequestHeader A, Principal A, SelectedProvider A"]
        StateA["Own cached processors, fields, and Local state<br/>Own stream and task"]
    end
    subgraph B["Connection B / Execution B"]
        ResourcesB["Own hecs World and resource entity<br/>RequestHeader B, Principal B, SelectedProvider B"]
        StateB["Own cached processors, fields, and Local state<br/>Own stream and task"]
    end
```

RouterModel wraps the same Arc<Model> in both entities. Shared<T> accesses shared services; Resources and processor state remain private.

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

Plugins register cloneable processor prototypes or configure_stage factories for non-Clone structs. Omitting a plugin omits its registrations; runtime removal is unsupported. StageLabel identifies a stage by type. run_stage is sequential; run_stage_async supports concurrency. Registration never invokes a stage.

chain/before/after define dependencies. Missing optional targets have no effect. Access conflicts prevent overlap but do not establish producer/consumer order. False run_if skips its processor and releases dependents.

## Stage execution workflow

After authorization inserts Principal, check_limits and inspect_header may overlap. The driver waits for the entire stage before entering BodyStarted.

```mermaid
flowchart TB
    Driver["Connection::run<br/>Insert RequestHeader; await HeaderReceived"]
    subgraph Header["HeaderReceived: example consumer processors"]
        Auth["authorize<br/>Owned&lt;RequestHeader&gt; + Shared&lt;AuthService&gt;<br/>ContextWriter queues Principal"]
        Apply["SEC applies pending Principal<br/>Drain active workers before structural insertion"]
        Limits["check_limits<br/>Owned&lt;Principal&gt; + Shared&lt;QuotaService&gt;"]
        Inspect["inspect_header<br/>Res&lt;RequestHeader&gt; + Local&lt;u32&gt;"]
        Done["HeaderReceived completes<br/>Both branches must succeed"]
        Auth --> Apply
        Apply --> Limits
        Apply --> Inspect
        Limits --> Done
        Inspect --> Done
    end
    Driver --> Auth
    Done --> Body["Driver calls BodyStarted"]
    Body --> Select["select_provider<br/>Shared&lt;ProviderPool&gt; supplies cached availability"]
    Select --> Selected["SEC applies SelectedProvider Resource"]
    Selected --> Read["inspect_provider<br/>Res&lt;SelectedProvider&gt;"]
```

Both branches use after(authorize); selection/inspection use chain(). Authorization errors prevent dependent work. Local<u32> is processor-private state.

Initialization rejects cycles and conflicting parameters. SEC caches counters and conflict bitsets. Pending inserts pause admission, drain workers, then apply in registration order before dependents start.

Conditions contribute resource access too. Custom structs default to running alone unless they declare compatible access; registration cannot override that declaration. Maximum parallelism comes from App and defaults to available CPU parallelism.

## Resource access and failure boundaries

Resources holds Arc<hecs::World> and one entity. Workers temporarily share the World.

Res/ResMut are hecs borrow guards. Missing Resources return errors; undeclared conflicts panic and invalidate the stage. SEC adds no unsafe code or borrow counters.

async_processor uses Owned snapshots, Shared handles, or ContextWriter without borrowing components across await. ContextWriter queues invocation-local insertions; its mutex only protects the queue. Applying inserts requires workers to release the World.

Failure stops new work; running siblings may finish and retain successful writes. Failed/skipped invocations discard their queued inserts. Direct mutations and external effects are not rolled back. Cancellation invalidates the stage: drop the Execution. Async tasks abort; already-running blocking work may finish, but canceled deferred writes are not applied. Consumers own network cancellation and idempotency.

The synchronous runner rejects async processors. SEC has no Router/Core/HTTP/database/provider dependency. Consumers own lifecycle, buffering, fallback, and persistence; queries/output piping remain future APIs. See [Router usage](https://github.com/Midwess/compallm/wiki/Llm-router#example-plugin-workflow).
