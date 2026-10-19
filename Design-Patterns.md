# Design patterns

## Part 1 three existing GoF patterns

This analysis examines how Rerun configures recording streams, combines log destinations, and updates spatial topology after storage changes.
The evidence comes from local source revision `151102da35b14cd3c4c46040c27478c438229aa9`.
Rust structs are shown as UML classes and traits as UML interfaces; only members relevant to each pattern are shown.
Method parameters omit Rust receiver syntax in the diagrams, while code excerpts retain it.
Generic type bounds are abbreviated in the diagrams and retained in source excerpts.

### Pattern 1 observer

**Design pattern used: Observer (behavioral).**

**GoF explanation:** Observer creates a one-to-many relationship: when one object, the subject, changes, its registered observers are notified so they can respond.
The subject talks to a shared Observer interface instead of depending on every concrete observer class.
The standard roles are Subject, Observer, ConcreteSubject, and ConcreteObserver.
It is behavioral because it organizes communication between objects.

**Everyday example:** people subscribe to delivery updates; the service notifies them when the status changes rather than making each person repeatedly check.
Each subscriber decides how to react.

**How Rerun applies it:**
Observer lets an object announce changes to other objects that have registered an interest in them.
In Rerun, the object announcing changes is `ChunkStore`, and one object listening for those changes is `SpatialTopologyStoreSubscriber`.
Spatial topology means the relationships between entities' coordinate spaces, such as how a camera projection connects a 3D space to a 2D image.

**How it works in this code:**

1. `SpatialTopologyStoreSubscriber::subscription_handle()` registers a subscriber with `ChunkStore::register_subscriber()` the first time the handle is requested.
2. Registration puts the subscriber in the shared `SUBSCRIBERS` list.
3. When storage changes are finalized and change notifications are enabled, `ChunkStore` creates events describing the changes and calls `on_events()`.
4. That method walks the subscriber list and calls each subscriber's implementation of `on_events()`.
5. The spatial topology subscriber checks for `SchemaAddition` events, examines the new columns' entity paths and component descriptors, and updates the affected recording's spatial relationships.

For example, when newly discovered columns describe a camera's pinhole projection, the subscriber can update the topology used by spatial views.
The store only needs to know how to notify the `ChunkStoreSubscriber` interface; the subscriber decides how that change affects spatial topology.


**Roles:** `ChunkStore` is the subject, `ChunkStoreSubscriber` is the observer interface, and `SpatialTopologyStoreSubscriber` is a concrete observer.
`ChunkStoreEvent` carries the change notification.
The observer registry is the module-level `SUBSCRIBERS` static in `subscribers.rs`, shared across stores rather than owned by each individual subject.

```mermaid
classDiagram
    class ChunkStore {
        +register_subscriber(subscriber: Box~dyn ChunkStoreSubscriber~) ChunkStoreSubscriberHandle
        ~on_events(events: &[ChunkStoreEvent]) void
    }
    class ChunkStoreSubscriber {
        <<interface>>
        +name() String
        +on_events(events: &[ChunkStoreEvent]) void
        +on_drop(store_id: &StoreId) void
    }
    class SpatialTopologyStoreSubscriber {
        -topologies: HashMap~StoreId, SpatialTopology~
        +subscription_handle() ChunkStoreSubscriberHandle
        +on_events(events: &[ChunkStoreEvent]) void
    }
    class ChunkStoreEvent {
        +store_id: StoreId
        +diff: ChunkStoreDiff
    }
    ChunkStore ..> ChunkStoreSubscriber : notifies through global registry
    ChunkStoreSubscriber <|.. SpatialTopologyStoreSubscriber
    ChunkStore ..> ChunkStoreEvent : emits
    ChunkStoreSubscriber ..> ChunkStoreEvent : receives
```

**Source excerpts:** `crates/store/re_chunk_store/src/subscribers.rs`, registration and notification methods (tracing and comments omitted).

```rust
pub fn register_subscriber(
    subscriber: Box<dyn ChunkStoreSubscriber>,
) -> ChunkStoreSubscriberHandle {
    let mut subscribers = SUBSCRIBERS.write();
    subscribers.push(RwLock::new(subscriber));
    ChunkStoreSubscriberHandle(subscribers.len() as u32 - 1)
}

pub(crate) fn on_events(events: &[ChunkStoreEvent]) {
    let subscribers = SUBSCRIBERS.read();
    for subscriber in subscribers.iter() {
        subscriber.write().on_events(events);
    }
}
```

`crates/views/re_view_spatial/src/spatial_topology.rs` registers the concrete observer:

```rust
pub fn subscription_handle() -> ChunkStoreSubscriberHandle {
    static SUBSCRIPTION: OnceLock<ChunkStoreSubscriberHandle> = OnceLock::new();
    *SUBSCRIPTION.get_or_init(|| ChunkStore::register_subscriber(Box::<Self>::default()))
}
```

**Problem solved here:** spatial views need to discover relationships between entities, including coordinate systems and pinhole projections, when new component columns appear.
`SpatialTopologyStoreSubscriber::on_events` filters `SchemaAddition` events and updates the corresponding store's topology through `on_store_diff`.
Storage can publish changes without depending on the spatial viewer or knowing its topology rules.
Without this notification boundary, the viewer would need repeated discovery scans or storage mutation paths would need direct calls into viewer-specific topology logic.
This is Observer because registered objects receive change notifications through an interface, rather than merely being polled by a client.

**Evidence:** `crates/store/re_chunk_store/src/subscribers.rs:20,121,249`; `crates/store/re_chunk_store/src/store.rs:890` (`finalize_events` notifies when `enable_changelog` is true); `crates/views/re_view_spatial/src/spatial_topology.rs:128,160`.
Subscribers are global and notification order is unspecified; registration before store creation is needed to guarantee that no events are missed.

### Pattern 2 builder

**Design pattern used: Builder (creational).**

**GoF explanation:** Builder separates the construction of a complex object from its representation, allowing a construction process to produce different representations.
A Builder defines construction steps, a ConcreteBuilder implements them, and a Director or caller controls their sequence to produce a Product.
It is creational because it organizes object creation.
The classic GoF structure often has several concrete builders; Rerun uses a fluent Rust variation with configuration steps and terminal methods that create the finished stream.

**Everyday example:** choosing bread, filling, and extras before receiving a completed sandwich illustrates step-by-step construction.
The completed sandwich is the product; GoF additionally emphasizes separating the construction process from the resulting representation.

**How Rerun applies it:**
Builder separates choosing an object's settings from constructing the finished object.
In Rerun, `RecordingStreamBuilder` collects settings, then constructs a `RecordingStream`, the SDK object used to log recording data.

**How it works in this code:**

1. The caller creates a `RecordingStreamBuilder` with an application ID.
2. Methods such as `enabled()` and `batcher_config()` store configuration choices in the builder.
3. Each configuration method returns the updated builder, so the caller can chain the methods.
4. A terminal method such as `buffered()`, `connect_grpc()`, or `save()` consumes the builder and chooses where logged data will go.
5. The shared `create_recording_stream()` method resolves the configuration and creates the finished stream, including any requested blueprint activation.

For example, `RecordingStreamBuilder::new("rerun_example_camera_demo").enabled(true).buffered()` configures an enabled recording and then creates a stream that initially buffers messages in memory.
The caller reads the configuration choices by name instead of supplying a long list of constructor arguments.
The builder is the object being configured; the returned recording stream is the finished object the caller uses.


**Roles:** `RecordingStreamBuilder` is the concrete builder and `RecordingStream` is its product.
The SDK caller supplies the construction sequence, serving the director role without a separate director class.
This is an idiomatic fluent Rust form of Builder, with one concrete builder and several terminal construction methods rather than a hierarchy of builder classes.

```mermaid
classDiagram
    class RecordingStreamBuilder {
        -application_id: ApplicationId
        -recording_id: Option~RecordingId~
        -enabled: Option~bool~
        -batcher_config: Option~ChunkBatcherConfig~
        +new(application_id: impl Into~ApplicationId~) RecordingStreamBuilder
        +enabled(enabled: bool) RecordingStreamBuilder
        +recording_id(recording_id: impl Into~RecordingId~) RecordingStreamBuilder
        +batcher_config(config: ChunkBatcherConfig) RecordingStreamBuilder
        +buffered() RecordingStreamResult~RecordingStream~
        +connect_grpc() RecordingStreamResult~RecordingStream~
        -create_recording_stream(function_name: &str, sink_factory: FnOnce) RecordingStreamResult~RecordingStream~
    }
    class RecordingStream {
        +set_sink(new_sink: Box~dyn LogSink~) void
    }
    RecordingStreamBuilder ..> RecordingStream : constructs
```

**Source excerpts:** `crates/top/re_sdk/src/recording_stream.rs`, two configuration methods and one terminal construction method.

```rust
pub fn enabled(mut self, enabled: bool) -> Self {
    self.enabled = Some(enabled);
    self
}

pub fn batcher_config(mut self, config: ChunkBatcherConfig) -> Self {
    self.batcher_config = Some(config);
    self
}

pub fn buffered(self) -> RecordingStreamResult<RecordingStream> {
    self.create_recording_stream("buffered", || {
        Ok(Box::new(crate::log_sink::BufferedSink::new()))
    })
}
```

**Problem solved here:** creating a stream involves recording identity, enablement, batching, hooks, properties, optional blueprint activation, and a log destination.
The builder holds those choices until a terminal method consumes it.
`buffered`, `connect_grpc`, and `save` share `create_recording_stream`, which resolves settings, constructs the stream with the chosen sink, and sends the optional blueprint; disabled recording creates a disabled stream without calling the sink factory.
Without the builder, SDK callers would repeatedly assemble the internal constructor arguments or need numerous constructors for combinations of optional settings and destinations.
Returning `Self` from setters is only part of the evidence: the separate configuration object, shared construction process, and finished `RecordingStream` establish the Builder structure.

**Evidence:** `crates/top/re_sdk/src/recording_stream.rs:175,273,360,396,466,567,713,783`.

### Pattern 3 composite

**Design pattern used: Composite (structural).**

**GoF explanation:** Composite arranges objects into part-whole trees and allows clients to treat individual objects and groups uniformly.
A Component defines common operations, a Leaf represents an individual object, and a Composite contains child components while implementing the same operations.
A group delegates work to its children; those children can themselves be groups where nesting is supported.
It is structural because it organizes how objects are combined.

**Everyday example:** a drawing contains individual shapes and groups of shapes.
The same move operation can move one shape or a group, with the group moving its children.

**How Rerun applies it:**
Composite lets a group of objects be used through the same interface as one individual object.
In Rerun, a sink is a destination for log messages.
`MultiSink` groups several destinations together and behaves like a single `LogSink` to the recording pipeline.

**How it works in this code:**

1. Individual destinations implement the `LogSink` trait, which defines operations such as `send()` and `flush_blocking()`.
2. `MultiSink` owns a list of objects implementing that same trait.
3. `MultiSink` also implements `LogSink`, so it can be selected as a recording's destination just like an individual sink.
4. When the recording pipeline sends a message to `MultiSink`, its `send()` method clones the message and passes a copy to each child sink.
5. Each child handles its copy in its own way: `BufferedSink` stores it in memory, while `GrpcSink` forwards it to a server.

For example, a `MultiSink` containing a gRPC sink and a file sink sends the same recording data to a live viewer and an on-disk recording.
The recording pipeline makes one call through `LogSink`; the composite handles distributing the message to both destinations.
The common interface is what makes the group usable wherever a single sink is expected.


**Roles:** `LogSink` is the component interface, `MultiSink` is the composite, and `BufferedSink` and `GrpcSink` are concrete leaves.
`RecordingStream` is a client of the component interface; its forwarding thread sends messages through a dynamically selected sink.

```mermaid
classDiagram
    class LogSink {
        <<interface>>
        +send(msg: LogMsg) void
        +send_all(messages: Vec~LogMsg~) void
        +flush_blocking(timeout: Duration) Result~(), SinkFlushError~
    }
    class MultiSink {
        -0: RwLock~Vec~Box~dyn LogSink~~~
        +new(sinks: Vec~Box~dyn LogSink~~) MultiSink
        +send(msg: LogMsg) void
        +flush_blocking(timeout: Duration) Result~(), SinkFlushError~
    }
    class BufferedSink {
        -0: Mutex~Vec~LogMsg~~
        +send(msg: LogMsg) void
    }
    class GrpcSink {
        +send(log_msg: LogMsg) void
    }
    class RecordingStream {
        +set_sink(new_sink: Box~dyn LogSink~) void
    }
    LogSink <|.. MultiSink
    LogSink <|.. BufferedSink
    LogSink <|.. GrpcSink
    MultiSink "1" *-- "0..*" LogSink : owns children
    RecordingStream ..> LogSink : selects destination
```

**Source excerpts:** `crates/top/re_sdk/src/log_sink.rs`, composite construction and dispatch (attributes omitted).

```rust
pub struct MultiSink(RwLock<Vec<Box<dyn LogSink>>>);

impl MultiSink {
    pub fn new(sinks: Vec<Box<dyn LogSink>>) -> Self {
        Self(RwLock::new(sinks))
    }
}

impl LogSink for MultiSink {
    fn send(&self, msg: LogMsg) {
        for sink in self.0.read().iter() {
            sink.send(msg.clone());
        }
    }
    // Other LogSink methods omitted.
}

impl LogSink for BufferedSink {
    fn send(&self, msg: LogMsg) {
        self.0.lock().push(msg);
    }
    // Other LogSink methods omitted.
}
```

**Problem solved here:** a recording can feed several destinations at once, such as a live viewer over gRPC and an on-disk recording.
`MultiSink` owns child sinks but implements the same interface as a single destination, so the recording pipeline can send once through `LogSink` and let the composite fan out messages.
It also coordinates flushing and shutdown; `flush_blocking` visits all children and retains the most severe error encountered.
Without this object, the forwarding pipeline would need a separate multi-destination path and duplicated dispatch and lifecycle logic.
This is Composite rather than only Strategy: the key relationship is that an aggregate contains objects of the same interface it implements, allowing a collection to be used as one component.
The public tuple conversion API restricts which sinks can be combined through `MultiSinkCompatible`; the UML shows the underlying `MultiSink::new` ownership structure and does not imply that every sink is accepted by that convenience API.

**Evidence:** `crates/top/re_sdk/src/log_sink.rs:39,140,151,308,332,574,629`; `crates/top/re_sdk/src/recording_stream.rs:450,1662,2183`.

## Part 2 a missing prototype for container hierarchies

**Selected issue:** [#7923: Add clone for view containers](https://github.com/rerun-io/rerun/issues/7923).
**Implementation branch:** `fix-7923-clone-view-containers`.
**Implementation commit:** [84b6da8994](https://github.com/donnyboy72/rerun/commit/84b6da89946a7826625f038fd3c805622d9a3c92) — `A8: Apply Prototype to ContainerBlueprint`.
**Final review fixes:** [1a2677e0da](https://github.com/donnyboy72/rerun/commit/1a2677e0da461965ff7c910c4ae3cd8fed13411a).
Both commits are published on the fork branch; no PR has been opened.
This replaces the abandoned table-cell Strategy proposal; that implementation was reverted on `a8-design-patterns`.

### What problem exists today

A container arranges viewer panels into tabs, rows, columns, or a grid, and can contain other containers.
Rerun can clone one view, but its Clone menu action only accepts `Item::View`.
A user who wants another copy of a configured dashboard must recreate its nested containers manually.

`ContainerBlueprint` has Rust's ordinary `Clone`, but that keeps the same identifier and child references.
It does not create an independent dashboard.
A correct copy must allocate new identifiers, copy every descendant, and replace references such as the active tab with references to the copied children.
This missing operation concerns the viewer's configuration; it does not copy the recorded sensor data.

**Assignment limitation:** this extends a missing capability rather than removing a demonstrated long conditional or duplicated reconstruction code.
Prototype already exists for individual views; the missing application is an independent copy of a whole container hierarchy.
The assignment justification is the identity and reference problem above, not an invented claim that Rerun already duplicates container-copying code.

### The GoF pattern and design

**Prototype is a creational GoF pattern:** create a new object by copying an existing configured object instead of rebuilding its configuration from scratch.
Here the selected container is the prototype.
The result is a recursively copied container hierarchy whose views retain their settings but receive new identifiers.

The implemented responsibility split is:

- The context menu requests a copy and selects the result.
- `ViewportBlueprint` locates the hierarchy and coordinates insertion into the existing layout.
- `ContainerBlueprint` copies its settings and remaps its child references.
- The existing `ViewBlueprint::duplicate()` copies each view, including its stored properties and overrides.

```mermaid
classDiagram
    class CloneContentsAction {
        +process_container(ctx: ContextMenuContext, container_id: ContainerId) void
    }
    class ViewportBlueprint {
        +duplicate_container(container_id: ContainerId, ctx: ViewerContext) Option~ContainerId~
    }
    class ContainerBlueprint {
        +id: ContainerId
        +contents: Vec~Contents~
        +active_tab: Option~Contents~
        -duplicate(id: ContainerId, duplicate_child: FnMut) Option~ContainerBlueprint~
    }
    class ViewBlueprint {
        +id: ViewId
        +duplicate(store_context: ActiveStoreContext, query: LatestAtQuery) ViewBlueprint
    }
    CloneContentsAction ..> ViewportBlueprint : requests copy
    ViewportBlueprint ..> ContainerBlueprint : copies recursively
    ViewportBlueprint ..> ViewBlueprint : reuses existing prototype operation
    ContainerBlueprint o-- ContainerBlueprint : nested containers
    ContainerBlueprint o-- ViewBlueprint : child views
```

These are the implemented class names; method argument types are abbreviated in the diagram.
The `id` parameter of `ContainerBlueprint::duplicate` is the new container identifier, and `duplicate_child` is a callback returning each independently copied child.
Rust structs represent classes; the copy operations are an idiomatic Prototype implementation without an artificial inheritance hierarchy.

### Connection to GRASP

**Information Expert:** the blueprint model has the information needed to copy layouts, settings, and references.
**Low Coupling and High Cohesion:** the context menu requests duplication rather than reconstructing every container and view property itself.
The proposal supplies this missing responsibility in the model and avoids introducing that construction knowledge into the UI.

## Part 3 implement container cloning

**Implemented, verified, and published to the fork.**
Commit: `84b6da8994` — `A8: Apply Prototype to ContainerBlueprint`.
The source branch is published to the fork; no PR was opened.
The original assignment branch `a8-design-patterns` remains available with the separate Part 4 commit.

### Before

The menu action explicitly accepted only views:

```rust
fn supports_item(&self, _ctx: &ContextMenuContext<'_>, item: &Item) -> bool {
    matches!(item, Item::View(_))
}
```

`ViewBlueprint::duplicate()` already created an independent copy of one view.
`ContainerBlueprint` only had Rust's ordinary `Clone`, which retains its identifier and child references.
There was no independent container-subtree duplication operation and no container Clone menu item.

### After

The renamed `CloneContentsAction` accepts both kinds of blueprint content:

```rust
fn supports_item(&self, _ctx: &ContextMenuContext<'_>, item: &Item) -> bool {
    matches!(item, Item::View(_) | Item::Container(_))
}
```

Its container handler asks the model for the copy and selects the new container:

```rust
fn process_container(&self, ctx: &ContextMenuContext<'_>, container_id: &ContainerId) {
    if let Some(new_id) = ctx
        .viewport_blueprint
        .duplicate_container(container_id, ctx.viewer_context)
    {
        ctx.viewer_context
            .command_sender()
            .send_system(SystemCommand::set_selection(Item::Container(new_id)));
    }
}
```

The concrete Prototype operation is a private helper owned by `ContainerBlueprint`:
Only `ViewportBlueprint::duplicate_container()` is exposed to the context-menu crate.

```rust
fn duplicate(
    &self,
    id: ContainerId,
    mut duplicate_child: impl FnMut(Contents) -> Option<Contents>,
) -> Option<Self> {
    let contents = self
        .contents
        .iter()
        .copied()
        .map(&mut duplicate_child)
        .collect::<Option<Vec<_>>>()?;
    let active_tab = self.active_tab.and_then(|active| {
        self.contents
            .iter()
            .position(|child| *child == active)
            .map(|index| contents[index])
    });

    Some(Self {
        id,
        contents,
        active_tab,
        ..self.clone()
    })
}
```

In plain language: copy the settings, replace every child with its own copy, and point the active tab at the corresponding copied child.
`ViewportBlueprint::duplicate_container_tree()` supplies the recursive callback: containers repeat this operation, while views reuse `ViewBlueprint::duplicate()` to retain their stored properties and entity overrides.

Before traversing the hierarchy, the command snapshots the current working layout with `ContainerBlueprint::from_egui_tiles_container()`.
Saving and cloning share the same internal tile-to-blueprint mapping, including newly added containers and temporary single-view tab wrappers.
Names are retained from the stored container model; layout kind, children, proportions, visibility, and active tabs come from the current tree.
The whole subtree is constructed before insertion, so a missing descendant does not leave a partly inserted copy.
Insertion is queued as `ViewportCommand::DuplicateContainer` and applied at the end of the frame, matching Rerun's existing layout-edit workflow.
A normal copy is placed immediately after the original in the same parent.
Copying the root creates a new tab container holding the original and its copy.
The copy is activated when necessary so it is visible inside a tab parent.

### Review follow-up: command ordering and helper visibility

The original implementation commit is `84b6da8994`.
The separate [review follow-up](https://github.com/donnyboy72/rerun/commit/1a2677e0da461965ff7c910c4ae3cd8fed13411a), `1a2677e0da` (`fix: clone the current queued viewport layout`), fixes command ordering and broadens regression coverage.
Both source commits are now published to the fork.

**Rule:** Clone includes earlier layout commands in the same queue and excludes later commands.
For example, changing a dashboard from Grid to Horizontal and then cloning it produces a Horizontal copy.
Cloning it first and then changing the original to Horizontal leaves the copy as Grid.

A regression test reproduced the original defect before the fix: the original became Horizontal, but its copy stayed Grid.
The cause was two representations of the layout: earlier commands updated the working tree, while cloning still read the older container map.
The fix builds an in-memory snapshot from the working tree when the Clone command executes, without saving or reloading the database midway through processing.
Recursive copying then uses that snapshot.

The container-level `duplicate()` helper is now private because it only serves this implementation.
The menu-facing `ViewportBlueprint::duplicate_container()` remains public.
This changes visibility, not the Prototype responsibilities or normal menu behavior.

### Where the change sits in the program

```mermaid
flowchart LR
    User[User right-clicks a container] --> Menu[Viewer context menu: CloneContentsAction]
    Menu --> Model[ViewportBlueprint: request and coordinate copy]
    Model --> Queue[ViewportCommand: DuplicateContainer]
    Queue --> Snapshot[At this command: snapshot the current working layout]
    Snapshot --> Copy[Copy the entire subtree from that snapshot]
    Copy --> Container[ContainerBlueprint.duplicate: settings and child references]
    Copy --> View[Existing ViewBlueprint.duplicate: view settings and overrides]
    Container --> Store[Blueprint store: viewer configuration]
    View --> Store
    Store --> Viewer[Next frame: viewer displays the independent layout]
    Data[Recorded entity data] --> Viewer
```

This code runs in the Rust viewer, not in the SDK.
The blueprint store holds display instructions; the recording supplies the data those views display.
Copying a layout does not duplicate recorded data or automatically change entity paths.

### Before and after example

```text
Before:                         After cloning Robot dashboard:
Workspace                       Workspace
  Robot dashboard                 Robot dashboard
    Robot positions                 Robot positions
    Notes tabs                      Notes tabs
      Setup                           Setup
      Checklist                       Checklist
  Walkthrough                     COPY dashboard
                                    COPY positions
                                    Notes tabs
                                      Setup
                                      Checklist
                                  Walkthrough
```

The `COPY` names were edited after cloning in the recording to demonstrate independence.
The original names stayed unchanged.
The copied Notes tabs retained the same initially active Checklist tab.

### Before and after viewer recordings

These are actual captures of the source-built viewer, sampled at two frames per second, using the same `container_clone.rrd` file.
They are silent screen recordings, not a simulated animation.
Brief pauses are included to make the menus and names readable.
The unchanged viewer was built before enabling the new code; both versions were built with `cargo build -p re_viewer --bin viewer --no-default-features`.

**Before, 13 seconds:** the container menu has no Clone item; the individual view menu does.

![Before: container menu has no Clone action](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/container-clone-before.gif)

[Open or download the before video](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/container-clone-before.mp4).

**After, 23 seconds:** clone the dashboard, observe the nested copy, rename its container and one view, and select the original to show its names are unchanged.

![After: independently clone the nested dashboard](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/container-clone-after.gif)

[Open or download the after video](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/container-clone-after.mp4).

The reproducible demo source and full-resolution captures are saved in the course workspace under `rerun_demos/container_clone_7923/`.
Diagram source is committed under `/docs` in the implementation repository.

### What is easier to change

**Container-copying rules can now change inside the blueprint model without teaching the context menu how to reconstruct layouts, nested containers, or view settings.**
Users can also reuse a configured dashboard without manually rebuilding its hierarchy.

### Validation

- All 21 tests passed across `re_viewport_blueprint` and `re_context_menu`, using `cargo nextest run --all-features --no-fail-fast`.
- Twelve cloning regression tests now cover the original four scenarios plus eight review-follow-up scenarios: queue order, moved children, sizing and tab changes, newly added views and containers, every parent layout, independent view overrides, and replaced trees with temporary tabs.
- The nested test checks all four container kinds, an empty hidden container, fresh identifiers, names, visibility, row and column shares, grid column count, remapped active tabs, view origins, entity filters, title-bar settings, and copied stored entity overrides.
- A persisted rename and visibility change on the copied container leaves the original unchanged.
- Changing a copied view's stored visibility override, then saving and reloading, leaves the original override unchanged.
- Insertion between siblings is tested in Tabs, Horizontal, Vertical, and Grid parents, preserving unaffected siblings' order and applicable sizing settings.
- The stale-layout regression failed before the fix and passes afterward.
- Clippy passed for both affected crates with all targets and features, without warnings.
- Rust formatting passed, and the modified development viewer built successfully.
- Manual viewer verification confirmed the new menu action, copied nested tabs, independent container and view names, and the unchanged original.
- The rebuilt review-follow-up viewer was checked again on October 18: nested cloning and independent container renaming still work.
  The original before/after videos are retained as evidence of the unchanged normal behavior.
- The complete final fast-lint run passed, covering code generation, repository conventions, Rust formatting, Python formatting and typing, spelling, file sizes, and notebook cleanliness.
  Final lint review corrected the new test's iterator style and a short-hash spelling false positive; the file-size check also passed after staging the renamed source file.

**Limits:** this is a development viewer build and focused regression testing, not a claim that every platform and the entire repository test suite were tested.
Maintainers have not reviewed or accepted this change.

## Part 4 apply information expert to datatype naming

`DataTypeUi` previously maintained a primitive-name lookup table, and the documentation generator maintained another, even though Arrow's `DataType` and the generator's `AtomicDataType` already provide names through `Display`.
I removed those lookups and delegated naming to the datatype objects, applying GRASP Information Expert while leaving UI hierarchy and Markdown layout with their existing consumers.
This reduces duplicated naming responsibility and aligns non-nested UI labels with table formatting, including preserving the distinction between `Utf8` and `LargeUtf8` and between `Binary` and `LargeBinary`.

### Before and after code

These excerpts come from the parent and result of [the Part 4 commit](https://github.com/donnyboy72/rerun/commit/c51f3bc97829fce3f04125f94b6c098cb6c9a78f).
They show the naming changes; surrounding layout code is omitted.

**Viewer before:** `DataTypeUi` first tried its own lookup and only asked the datatype for a name when that lookup had no answer.
The following is the non-nested branch of its existing match expression:

```rust
non_nested => {
    let label = simple_data_type_string(non_nested)
        .map(|s| s.to_owned())
        .unwrap_or_else(|| non_nested.to_string());
    DataTypeUi {
        type_name: label,
        content: None,
    }
}
```

That branch used this hand-written lookup:

```rust
pub(crate) fn simple_data_type_string(datatype: &DataType) -> Option<&'static str> {
    match datatype {
        DataType::Null => Some("Null"),
        DataType::Boolean => Some("Boolean"),
        DataType::Int8 => Some("Int8"),
        DataType::Int16 => Some("Int16"),
        DataType::Int32 => Some("Int32"),
        DataType::Int64 => Some("Int64"),
        DataType::UInt8 => Some("UInt8"),
        DataType::UInt16 => Some("UInt16"),
        DataType::UInt32 => Some("UInt32"),
        DataType::UInt64 => Some("UInt64"),
        DataType::Float16 => Some("Float16"),
        DataType::Float32 => Some("Float32"),
        DataType::Float64 => Some("Float64"),
        DataType::Utf8 | DataType::LargeUtf8 => Some("Utf8"),
        DataType::Binary | DataType::LargeBinary => Some("Binary"),
        _ => None,
    }
}
```

**Viewer after:** the lookup was removed, and the branch asks the datatype for its name directly:

```rust
non_nested => DataTypeUi {
    type_name: non_nested.to_string(),
    content: None,
},
```

In plain language, `to_string()` asks the datatype to describe itself as text using its existing `Display` implementation.
For example, `LargeBinary` now produces the label `LargeBinary` instead of being renamed `Binary` by the extra lookup.
`content: None` is unchanged: this branch has no expandable child fields to display.

**Documentation before:** the generator also maintained its own list of names:

```rust
fn atomic_datatype_docs(page: &mut String, datatype: &AtomicDataType) {
    match datatype {
        AtomicDataType::Null => page.push_str("Null"),
        AtomicDataType::Boolean => page.push_str("Boolean"),
        AtomicDataType::Int8 => page.push_str("Int8"),
        AtomicDataType::Int16 => page.push_str("Int16"),
        AtomicDataType::Int32 => page.push_str("Int32"),
        AtomicDataType::Int64 => page.push_str("Int64"),
        AtomicDataType::UInt8 => page.push_str("UInt8"),
        AtomicDataType::UInt16 => page.push_str("UInt16"),
        AtomicDataType::UInt32 => page.push_str("UInt32"),
        AtomicDataType::UInt64 => page.push_str("UInt64"),
        AtomicDataType::Float16 => page.push_str("Float16"),
        AtomicDataType::Float32 => page.push_str("Float32"),
        AtomicDataType::Float64 => page.push_str("Float64"),
    }
}
```

Its atomic-type branch called that helper:

```rust
DataType::Atomic(atomic) => {
    atomic_datatype_docs(page, atomic);
}
```

**Documentation after:** the helper was removed, and the branch uses the atomic datatype's existing display behavior:

```rust
DataType::Atomic(atomic) => {
    write!(page, "{atomic}").ok();
}
```

Here, `write!` appends the datatype's name to the documentation text in `page`.
The `{atomic}` expression uses the generator datatype's already-derived `Display` implementation.
The names in the generated documentation remain the same, but the documentation writer no longer maintains another list of them.

**GRASP connection:** Information Expert assigns naming to the datatype objects that already supply the names.
The UI still handles screen layout, and the generator still handles documentation layout.

### Before and after who supplies datatype names

Before the change, consumers repeated naming rules that datatype objects already provided.
Afterward, consumers ask those objects for their names and retain their own display or documentation layout work.

```mermaid
flowchart TB
    subgraph before[Before the change]
        BU["DataTypeUi: screen code maintains a primitive-name lookup"]
        BD["Documentation generator: maintains another atomic-name lookup"]
        BT["Table formatter: already asks Arrow for names"]
        BA["Arrow DataType: already provides Display names"]
        BG["Generator AtomicDataType: already provides Display names"]
        BT -->|"Uses existing names"| BA
    end
    subgraph after[After the change]
        AU["DataTypeUi: builds the screen display"]
        AT["Table formatter: builds text tables"]
        AD["Documentation generator: builds Markdown"]
        AA["Arrow DataType: supplies names through Display"]
        AG["Generator AtomicDataType: supplies names through Display"]
        AU -->|"Asks for non-nested type names"| AA
        AT -->|"Already asks for datatype names"| AA
        AD -->|"Asks for atomic type names"| AG
    end
```

There are two datatype models, so the result is not one universal naming object.
The UI and table formatting share Arrow's names, while generated documentation uses its own logical model.
For example, the screen now says `LargeBinary` when that is the actual type, instead of shortening its name to `Binary`.
The change removes duplicate primitive lookups; it does not unify every nested-type layout or implement the rest of issue #11071.

### Relationship to issue 11071

This is a focused contribution toward [issue #11071](https://github.com/rerun-io/rerun/issues/11071), which identifies overlapping datatype-formatting implementations.
It removes the duplicated primitive mappings in `DataTypeUi` and `atomic_datatype_docs` without creating a new abstraction or adding dependencies.
The UI and table formatter now both obtain non-nested names from Arrow's `Display`; documentation obtains atomic names from its own datatype model's derived `Display` implementation.
The generator uses a separate logical datatype model, so it continues to describe logical strings as `Utf8` rather than change its schema descriptions to physical storage types.

The observable UI change is that large-offset string and binary types are labeled `LargeUtf8` and `LargeBinary`, rather than being shortened to `Utf8` and `Binary`.
Other previously mapped primitive labels are unchanged, and parameterized types retain Arrow's existing names.
Full unification of nested-type presentation and the issue's additional syntax-highlighting request remain outside this refactoring; this commit does not claim to close the entire issue.

### Validation

Rust formatting and Clippy passed for both affected crates.
All 35 affected-crate tests passed with `cargo nextest run -p re_arrow_ui -p re_types_builder --all-features --no-fail-fast`, including the UI image tests.
A regression test compares non-nested UI labels with the actual table formatter for primitives, large-offset variants, and a timestamp.
The `LargeBinary` reference image was updated after visually confirming that the only change is its corrected datatype label.
Final fast lint checks passed, including generated-code consistency checking, confirming that replacing the documentation lookup does not change generated output.

Local commit message: `A8-GRASP: Refactor DataTypeUi to apply Information Expert`.

## Part 5 GoF and GRASP

GRASP helps assign responsibilities, while GoF patterns provide reusable structures for solving design problems.
For container cloning, Information Expert places copying rules with the blueprint objects that know their settings, and Low Coupling keeps those rules out of the context menu.
Prototype supplies the creation mechanism: use a configured container as the model for a new, independent hierarchy instead of making the menu rebuild it.
The separate Part 4 Information Expert refactoring delegates datatype names to the existing datatype implementations.

## Part 6 class presentation and question preparation

### Short presentation script for the new change

One existing pattern I found is Composite.
Rerun can combine several recording destinations behind the same interface, so a caller can send data to the combined destination without handling each destination separately.
It treats one destination and a group of destinations uniformly.

A container is a way to arrange panels in the viewer, like grouping windows into rows or tabs.
Before my change, Rerun could copy one panel, but it could not copy a whole group containing other groups.
That meant rebuilding a dashboard by hand if you wanted a similar one.

I used the Prototype pattern, which means making a new object by copying an existing configured object.
The existing dashboard is the model for the new one.
The tricky part is that a normal programming-language copy would keep the same identifiers and references to the same child panels.
That would not give us an independent dashboard.

My change gives every copied container and view a new identifier.
It copies the settings and reconnects the copied parents to the copied children.
For a tab group, it also keeps the corresponding tab selected.
The menu asks for a copy, and the blueprint model handles the details.

In the before recording, the container menu has no Clone option.
In the after recording, I clone the whole dashboard and rename the copied group and a copied panel.
The original names stay unchanged.
The two dashboards initially show the same recorded data; what I copied was the arrangement and display settings.

The focused test suites now pass all 21 tests.
The tests check independent identifiers, nested layouts, settings, selected tabs, stored overrides, and safe handling of missing objects.
Additional tests check command ordering, new layout objects, every parent layout, and independent edits to copied view settings.
I also built and operated the viewer to check the real menu behavior.

What is now easier to change is the copying behavior: those rules live in the blueprint model, so the menu does not need to understand every layout setting.

### Likely questions

**Why is this Prototype?**
The new hierarchy is created from an existing configured hierarchy rather than from an empty layout assembled by the menu.
The operation copies object configuration and gives the result independent identities.
It extends the existing Prototype-style view operation to containers.

**Why not just call Rust's `.clone()`?**
That would retain the original container identifier and references to the original children.
The new operation creates fresh identifiers and remaps those references.

**Are you copying the data?**
No.
The new views initially point to the same recorded entities.
Their display settings and placement can be edited independently.

**What does the active-tab test check?**
If the original tab group displays its second child, the copied group should display its copied second child, not refer back to the original tab.

**What do the tests prove?**
They exercise the blueprint copying and save/reload behavior, checking configuration and references.
The manual recording separately checks that the menu is available and that the user can operate the result.
They do not prove that every platform or every possible viewer interaction works.

**What happens if a child is missing?**
The subtree is constructed before insertion.
If a child cannot be copied, the operation does not insert a partial copied hierarchy.

**What if a layout edit and Clone happen in the same screen update?**
The commands run in order.
Clone snapshots the working layout at its position in the queue, so earlier edits are included and later edits do not change the copy.
A regression test reproduced the older-layout defect before this fix.

**Why is the copying helper private now?**
It is an internal step used by the viewport blueprint, rather than an operation other crates need to call directly.
The context menu still uses the public `duplicate_container()` method.

**Can you clone the top-level container?**
Yes.
The implementation places the original and its copy inside a new tab container.
A regression test covers that case.

**Is this a perfect match for the assignment?**
It implements a real GoF pattern for a missing creation operation, but it primarily adds a capability rather than removing existing duplicated code.
That limitation is stated in Part 2.

**Has Rerun accepted it?**
No.
It is a tested implementation published to my fork, and no PR has been opened.

## Review status

Parts 2 and 3 now document the implemented Prototype operation for issue #7923.
The code is published on [fix-7923-clone-view-containers](https://github.com/donnyboy72/rerun/tree/fix-7923-clone-view-containers); the wiki contains the before/after recordings.
Part 4 remains the separate Information Expert refactoring, commit `c51f3bc97829fce3f04125f94b6c098cb6c9a78f`, on the preserved assignment branch.
The published review follow-up is `1a2677e0da`.
[Diagram sources and documentation](https://github.com/donnyboy72/rerun/tree/fix-7923-clone-view-containers/docs) are committed on the same branch.
No PR has been opened.

## AI use log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-10-14 | OpenAI Codex | Read assignment 09, inspected the local Rerun source, and drafted Part 1 with Observer, Builder, and Composite role mappings, Mermaid class diagrams, code excerpts, and project-specific explanations. Created the local assignment branch. | Checked named structs, traits, fields, and methods against the local source. Traced subscriber registration and topology updates, builder terminal methods and shared construction, and composite message dispatch and flushing. Confirmed the documentation copies match and no implementation code was changed. Mermaid rendering has not yet been visually verified. Human review is pending. |
| 2026-10-14 | OpenAI Codex | Revised Part 1 to explicitly name each GoF pattern and category, define it in plain language, and explain its execution sequence with a Rerun example. | Kept the explanations aligned with the previously inspected registration, construction, and sink dispatch code. No implementation changes. |
| 2026-10-14 | OpenAI Codex | Inspected compression selection in Arrow payload conversion and drafted Part 2 proposing Strategy, with the current maintenance problem, proposed roles, GRASP rationale, implementation scope, and validation plan. | Read both compression branches, existing malformed-payload tests, and the related protobuf conversion path. Distinguished proposed types from existing code and recorded the limits of the proposal. No implementation changes. |
| 2026-10-14 | OpenAI Codex | Expanded Part 2 with a hypothetical third-algorithm maintenance example, proposed interface and byte ownership, encoding and decoding flows, and concrete benefits and costs. | Preserved the distinction between existing source and proposed pseudocode, the existing decompression limits, and the protocol compatibility requirements. No implementation changes. |
| 2026-10-14 | OpenAI Codex | Replaced the compression proposal with a Strategy for table cell configuration after reviewing existing preview-specific behavior in two callers. | Inspected the cell hierarchy, both serialization paths, and saved-blueprint and shared-preview tests. Recorded preservation of deduplication, logging order, public APIs, and separate validation rules. No implementation changes. |
| 2026-10-14 | OpenAI Codex | Implemented the approved table-cell Strategy and added a regression test for generic cell delegation and shared-view deduplication. | Focused Python formatting and Ruff checks passed. The matching SDK build succeeded, all 16 table-blueprint tests passed, and fast-lint passed including Python type checking and codegen consistency. No pushes or external posts. |
| 2026-10-14 | OpenAI Codex | Applied GRASP Information Expert to datatype naming for Part 4, removing duplicate UI and documentation primitive mappings and adding a cross-consumer naming regression test. | Rust formatting, Clippy, and final fast lint checks passed; all 35 affected-crate tests passed. Fetched missing Git LFS snapshot references, visually reviewed the intended LargeBinary label correction, and updated its one reference image. The documented scope is a focused contribution toward #11071, not the full syntax-highlighting request. |
| 2026-10-14 | OpenAI Codex | Wrote the Part 5 comparison paragraph connecting GoF Strategy to GRASP Information Expert and Low Coupling using the implemented table-cell refactoring. | Checked the named methods and responsibilities against the Part 3 implementation; confirmed the comparison is one Markdown paragraph and both local documentation copies match. No code changes. |
| 2026-10-14 | OpenAI Codex | Prepared a plain-language Part 6 presentation targeting four minutes, local diff commands, a glossary, and questions about behavior, tests, snapshots, and contribution scope. | Checked explanations against both implementation commits and test results. Distinguished the design refactoring from the visible label correction, affected-suite results from whole-project assurance, and investigated issues from implemented changes. Presentation timing requires human rehearsal. |
| 2026-10-14 | OpenAI Codex | Researched upstream issues and compared possible GoF and GRASP contributions with the assignment. Investigated #11110 using its public mesh archive and a small isolated glTF loader probe; the user selected the table-cell Strategy for Parts 2–3 and a focused #11071 refactoring for Part 4. | Verified issue activity through the GitHub API. Confirmed the sample model’s external files exist and its binary size matches the declaration; byte-only loading failed while path-based loading succeeded. No glTF fix was implemented and no issue comments or PRs were posted. |
| 2026-10-14 | OpenAI Codex | Updated the assignment AI Use Log and prepared the remaining comparison and presentation documentation for a separate documentation commit and user-authorized push to the fork. | Verified the push URL is `https://github.com/donnyboy72/rerun.git` and retained the two separate implementation commits. Prior validation: 16 Python tests, 35 Rust tests, SDK build, Clippy, formatting, UI snapshot review, and repository lint/codegen checks passed. Documentation lint passed and both local documentation copies match. Publication is authorized only to the fork branch; no upstream push or PR is included. |
| 2026-10-14 | OpenAI Codex | Prepared the completed Design Patterns page for user-authorized publication to the fork wiki and linked it from the wiki home page. | Verified the wiki push remote is `https://github.com/donnyboy72/rerun.wiki.git`, checked the page against the completed repository documentation, and updated publication status text. No upstream PR or upstream push is included. |
| 2026-10-14 | OpenAI Codex | Added two Mermaid before-and-after responsibility diagrams explaining the Part 2–3 Strategy and Part 4 Information Expert refactoring, with plain-language labels beside real type names. | Checked arrows against the implementation: cells own extra configuration, TableBlueprint retains shared-view coordination, and naming delegates to the two existing datatype models. Diagram source is also saved in the repository documentation. |
| 2026-10-14 | OpenAI Codex | Added a system-context diagram locating the cell Strategy in Python blueprint configuration and datatype naming in the Rust Viewer and separate documentation tool. | Checked the diagram against the changed source files and existing responsibilities; distinguished configuration from drawing, runtime from code generation, and the two datatype naming models. |
| 2026-10-15 | OpenAI Codex | Expanded Observer, Builder, Composite, and Strategy with GoF intent, standard roles, categories, and everyday examples before the project-specific explanations. | Checked that Observer describes one-to-many notification, Builder distinguishes construction from representation, Composite describes part-whole structure, and Strategy describes interchangeable behavior. Distinguished the fluent Rust Builder variation from the classic GoF structure. |
| 2026-10-15 | OpenAI Codex | Added the requested Minecraft analogy connection table to the Strategy explanation. | Mapped the analogy to the actual responsibilities of TableBlueprint, Column, _Cell, and PreviewCell, and clarified that the analogy is not Minecraft implementation documentation. |
| 2026-10-15 | OpenAI Codex | Simplified the Part 2 problem explanation into the two required pieces of preview configuration, the callers’ previous roles, and the new cell-owned behavior. | Preserved the distinction between view definitions and references, shared-view coordination, and before-change code excerpts. |
| 2026-10-16 | OpenAI Codex | Added before-and-after Rust code for both Part 4 naming changes, with plain-language explanations and a link to the implementation commit. | Extracted the UI branch and removed lookup functions directly from commit c51f3bc978 and its parent; checked the replacement documentation branch against the commit. No implementation changes. |
| 2026-10-16 | OpenAI Codex | Explained Observer’s role, table and column responsibilities, the Strategy before-and-after behavior using Minecraft, and the Part 4 Rust code. Clarified that non_nested is a match binding, datatype descriptions are separate from recorded values, and to_string produces a UI label rather than a cross-language data representation. Updated submission materials and synchronized the repository documentation with the wiki. | Checked explanations against both implementation commits and existing datatype naming code. Verified the wiki contains Parts 1–6 and six Mermaid diagrams, retained the two distinct code commits, and checked that diagram source is included under docs. No implementation code changed; previously passing results remain 16 Python tests and 35 Rust tests. |
| 2026-10-16 | OpenAI Codex | Replaced the Part 3 responsibility chart with the simpler before-and-after graph, replaced the Minecraft analogy with the TV-screen analogy, and included the view/channel connection and both workflows. | Checked that TableBlueprint retains shared-view definitions, Column retains common settings, and PreviewCell supplies dependencies and writes its extra configuration after delegation. |

| 2026-10-16 | OpenAI Codex | Investigated replacement issues, reviewed #7923, renamed the local branch, and began a Prototype implementation for cloning container hierarchies. Replaced the abandoned table-cell proposal in Parts 2, 3, and 5 and retired its presentation. Created a reproducible viewer demo for before/after recording. | Verified #7923 is open and unassigned with zero issue comments, inspected existing view duplication and container identity/reference behavior, and passed baseline Clippy for the two affected crates. Implementation and recordings are in progress; no PR opened. |

| 2026-10-16 | OpenAI Codex | Implemented Prototype for container hierarchies, added the Clone menu action and four regression tests, recorded actual before/after source-built viewers, and updated the wiki, diagrams, comparison, and presentation notes. | All 13 affected tests passed; all-target/all-feature Clippy passed without warnings; Rust formatting and the development viewer build passed. Verified container and view renaming in the copy leaves original names unchanged. The final complete fast-lint run passed after correcting iterator style, a short-hash spelling false positive, and staging the rename. Source implementation committed locally as 84b6da8994; no source push or PR. |

| 2026-10-18 | OpenAI Codex, independent review agent | Independently reviewed the container-cloning implementation for correctness, unnecessary complexity, test coverage, and Prototype assignment fit. | Review was read-only. Identified a queued-layout consistency concern and recommended non-tab-parent and independent-view-override tests; did not claim a reproduced UI failure or post anything upstream. |
| 2026-10-18 | OpenAI Codex | Implemented the review follow-up: snapshot the working tree at the Clone command, share the tile mapping with persistence, make the container-copy helper private, and add eight regression tests. Updated documentation, diagrams, and presentation questions. | First reproduced Grid versus Horizontal failure on the old implementation; all 21 affected tests now pass. All-target/all-feature Clippy, Rust formatting, full fast-lint, and the development viewer build passed. Verified nested cloning and independent renaming in the rebuilt viewer and retained the existing recordings. Committed the follow-up locally as `1a2677e0da`. Changes remain local except the authorized wiki publication; no source push or PR. |

| 2026-10-19 | OpenAI Codex | Published the completed container-cloning branch to the student fork after explicit authorization, verified the implementation and final-fix commit URLs, and updated wiki publication status and submission links. | Verified origin is donnyboy72/rerun, pushed only fix-7923-clone-view-containers to that fork, and confirmed both commits are accessible through GitHub. Existing tests and checks were unchanged. No PR was opened and nothing was pushed to rerun-io/rerun. |
