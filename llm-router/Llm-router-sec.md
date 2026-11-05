# SEC execution

[Home](https://github.com/Midwess/compallm/wiki/Home) → [LLM Router](https://github.com/Midwess/compallm/wiki/Llm-router) → SEC execution

## Ownership and status

The root sec crate is the proposed shared execution foundation. It uses only the Rust standard library and has no dependency on Core, Router, HTTP, PostgreSQL, Tokio, Bevy, or Shipyard. Router retains model ownership, TCP tasks, protocol parsing, and HeaderReceived/BodyStarted labels. SEC owns typed Resources, processors, stages, plugins, and execution state.

App registers stage definitions and shared resource handles. execution() snapshots those definitions and resources through Arc handles. Each Execution owns separate mutable Resources and executable stage instances. Stages and conditions are initialized lazily when reached, then cached with processor fields and Local state. Later App changes affect future executions only. Captured Arc values intentionally share their pointees; caller-owned state must use appropriate synchronization.

## Composition and execution

A Plugin implements build(&self, &mut App) to register resources and processors. add_plugins accepts a plugin or tuple. Omitting a plugin omits that capability in subsequently created executions. This is setup-time composition; runtime plugin removal and lifecycle cleanup are not provided.

App supports add_processors and configure_stage with arbitrary StageLabel types. Drivers explicitly call execution.run_stage(label). Registration alone never triggers a stage. Repeating a stage reuses its state and does not undo prior effects or restore input. Replay buffering and calling stages again in the desired order belong to Router plugins/drivers, not SEC.

A processor can be a safe Processor struct, function, or mutable closure. Res/ResMut provide checked connection-local resource access; Shared reads an Arc-backed App resource; Local retains processor state. ContextWriter queues insertion until processor success. Failed processors discard pending insertions and stop execution; existing ResMut changes are not rolled back. Typed missing-resource and borrow errors propagate as I/O errors.

## Ordering and conditions

chain adds dependencies between consecutive processors. before/after refer to registered processor types within the same stage; tuple constraints apply to the group. A stable topological order is prepared lazily and cached. Missing dependency targets and cycles fail before processors execute. Otherwise unordered processors use registration order. This executor is sequential; dependencies express correctness without claiming parallelism.

run_if evaluates a typed boolean or I/O-result condition before its processor. False skips that processor; dependent processors are not automatically denied or skipped. Security gates must return an error or explicitly guard downstream processors. Conditions have their own execution-local parameter state. A processor/condition failure stops the stage.

## Async boundary and limitations

Processors and conditions are synchronous. Socket/database futures stay in the consumer's driver or owned background tasks; no resource borrow is held across an await. SEC has no async processor conversion, output piping, arbitrary parallel resource access, entity queries, or persistence semantics in this foundation. Those require separate contracts before implementation.

Consumers use sec::prelude for App, Execution, Plugin, Resources, Res, ResMut, Shared, Local, ContextWriter, Processor, Stage, and stage configuration traits. Shared resources are inserted as Arc<T>; each execution references the same underlying shared value without a mutable SEC borrow. Shared mutable services manage their own synchronization.
