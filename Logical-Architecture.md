# Logical Architecture

## Architectural Style

Rerun uses a hybrid architecture built around layers, event-driven data flow, and client-server boundaries. The public SDK layer lives in `rerun_py/rerun_sdk/rerun` and `crates/top/re_sdk`; it converts user-facing archetypes and component batches into Arrow-backed rows and recording messages. The storage layer lives primarily in `crates/store`, where `re_log_encoding` transports messages, `re_entity_db` owns a recording's in-memory database, `re_chunk_store` stores chunked columnar data, and `re_query` provides read access. The presentation layer lives in `crates/viewer`; `re_viewer` coordinates application commands, `re_viewer_context` defines shared viewer abstractions, the `re_view_*` crates implement polymorphic views, and `re_renderer` performs rendering. Dependencies point from the SDK and Viewer toward shared storage and type crates rather than from storage back into the UI. Data also moves asynchronously through sinks, receivers, and commands, so this is not a textbook three-layer system: it is a layered core with event-driven ingestion and optional client-server transport.

Evidence: the root [`Cargo.toml`](https://github.com/donnyboy72/rerun/blob/main/Cargo.toml) groups workspace members under `crates/store`, `crates/top`, and `crates/viewer`; [`re_sdk`](https://github.com/donnyboy72/rerun/blob/main/crates/top/re_sdk/Cargo.toml) depends on logging, encoding, SDK type, gRPC, and URI crates; [`EntityDb`](https://github.com/donnyboy72/rerun/blob/main/crates/store/re_entity_db/src/entity_db.rs) owns the recording storage engine; and the [`ViewClass`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer_context/src/view/view_class.rs) interface is implemented by concrete view crates.

## Logical Architecture Diagram

Rerun is a visualization program that helps developers record and inspect data from systems such as robots and computer-vision applications.
Its architecture is a hybrid layered and event-driven architecture. In simple terms, the SDK receives data from the developer, the transport layer moves that data, the storage layer organizes it, and the Viewer displays it.
The arrows show the direction that information and dependencies move through these parts.

Client and Integration: This is where developers send data into Rerun using the SDK or command line.

Transport and Ingestion: This moves data from the SDK into the rest of Rerun.

Storage and Query: This stores the data and finds it when needed.

Viewer and Presentation: This displays the data and lets the user interact with it.

```mermaid
flowchart TB
    subgraph Clients[Client and Integration Layer]
        PySDK[rerun_py/rerun_sdk/rerun]
        RustSDK[crates/top/re_sdk]
        CLI[crates/top/rerun-cli]
    end

    subgraph Transport[Transport and Ingestion Layer]
        Bindings[rerun_py/src/python_bridge.rs]
        LogTypes[crates/store/re_log_types]
        Encoding[crates/store/re_log_encoding]
        Channels[crates/store/re_log_channel]
        GRPC[crates/store/re_grpc_client and re_grpc_server]
        Importers[crates/store/re_importer]
    end

    subgraph Storage[Storage and Query Layer]
        Chunk[crates/store/re_chunk]
        ChunkStore[crates/store/re_chunk_store]
        EntityDb[crates/store/re_entity_db]
        Query[crates/store/re_query]
        Types[crates/store/re_sdk_types and re_types_core]
    end

    subgraph Presentation[Viewer and Presentation Layer]
        Viewer[crates/viewer/re_viewer]
        ViewerContext[crates/viewer/re_viewer_context]
        Views[crates/viewer/re_view_*]
        GraphCollapse[Final project: crates/views/re_view_graph collapse and disclosure UI]
        GraphBlueprint[ViewProperty and blueprint persistence: saved node references]
        Renderer[crates/viewer/re_renderer]
        UI[crates/viewer/re_ui and panel crates]
    end

    PySDK --> Bindings
    Bindings --> RustSDK
    CLI --> RustSDK
    RustSDK --> LogTypes
    RustSDK --> Encoding
    RustSDK --> GRPC
    Importers --> LogTypes
    GRPC --> Encoding
    Encoding --> Channels
    Channels --> EntityDb
    LogTypes --> Chunk
    Types --> Chunk
    Chunk --> ChunkStore
    ChunkStore --> EntityDb
    EntityDb --> Query
    Viewer --> EntityDb
    Viewer --> ViewerContext
    ViewerContext --> Query
    ViewerContext --> Views
    Views --> Renderer
    Views --> GraphCollapse
    GraphCollapse --> GraphBlueprint
    style GraphCollapse fill:#ffe4a3
    style GraphBlueprint fill:#ffe4a3
    Viewer --> UI
```

The arrows show compile-time or direct runtime dependency direction. The SDK and Viewer depend on shared transport, storage, and type facilities; storage does not depend on the Viewer application. The editable source for all diagrams is committed in [`docs/logical-architecture.md`](https://github.com/donnyboy72/rerun/blob/main/docs/logical-architecture.md).

## Interaction Diagram 1 Log Time Aware Data

This diagram expands the `logObservation` system event from the earlier SSD. Every participant is a concrete class, struct, or protocol in the repository.

```mermaid
sequenceDiagram
    actor User as Developer
    participant RS as RecordingStream<br/>Python class
    participant AC as AsComponents<br/>Python protocol
    participant DCB as DescribedComponentBatch<br/>Python class
    participant PRS as PyRecordingStream<br/>Rust struct
    participant NRS as RecordingStream<br/>Rust struct

    User->>RS: log(entityPath, archetype, static)
    RS->>AC: as_component_batches()
    AC-->>RS: component batches
    loop each component batch
        RS->>DCB: component_descriptor()
        DCB-->>RS: descriptor
        RS->>DCB: as_arrow_array()
        DCB-->>RS: Arrow array
    end
    RS->>PRS: log_arrow_msg(entityPath, components, static)
    PRS->>PRS: build_row_from_components()
    alt temporal observation
        PRS->>NRS: record_row(entityPath, row, true)
    else static observation
        PRS->>NRS: record_row(entityPath, row, false)
    end
    NRS-->>User: log call returns
```

The Python [`RecordingStream`](https://github.com/donnyboy72/rerun/blob/main/rerun_py/rerun_sdk/rerun/recording_stream.py) delegates logging to [`_log.py`](https://github.com/donnyboy72/rerun/blob/main/rerun_py/rerun_sdk/rerun/_log.py), which obtains component descriptors and Arrow arrays. [`python_bridge.rs`](https://github.com/donnyboy72/rerun/blob/main/rerun_py/src/python_bridge.rs) defines `PyRecordingStream`, builds the row, and calls the native [`RecordingStream.record_row`](https://github.com/donnyboy72/rerun/blob/main/crates/top/re_sdk/src/recording_stream.rs).

## Interaction Diagram 2 Move the Time Cursor

This diagram expands `moveTimeCursor` from the Explore Recording Over Time SSD.

First, the user moves the cursor. The Viewer’s App receives a time-control command. It asks StoreHub for the active recording and its configuration. The TimeControl object then uses the recording’s EntityDb to find the data associated with the selected time.
After that, the Viewer refreshes the screen and displays the recording at the new time. The diagram opens the system box and shows the objects that cooperate after the user moves the cursor.

```mermaid
sequenceDiagram
    actor User as Analyst
    participant App as App
    participant CR as CommandReceiver
    participant SH as StoreHub
    participant EDB as EntityDb
    participant TC as TimeControl
    participant ED as ViewerEventDispatcher

    User->>App: move time cursor
    App->>CR: recv_system()
    CR-->>App: TimeControlCommands
    App->>SH: load_blueprint_and_caches(storeId, registry)
    App->>SH: active_blueprint_for_app(applicationId)
    SH-->>App: active blueprint
    App->>SH: entity_db(storeId)
    SH-->>App: EntityDb
    App->>TC: handle_time_commands(blueprintContext, EntityDb, commands)
    TC->>EDB: query timeline and recording state
    EDB-->>TC: time-aware data state
    TC-->>App: TimeControlResponse
    opt repaint required
        App->>App: request_repaint()
    end
    App->>ED: dispatch time-control event for EntityDb
    ED-->>User: updated views and time event
```

[`command_handling.rs`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer/src/app/command_handling.rs) receives `SystemCommand::TimeControlCommands`, gets the active blueprint and `EntityDb` from [`StoreHub`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer_context/src/store_hub.rs), invokes `TimeControl.handle_time_commands`, requests a repaint when needed, and dispatches the result. [`EntityDb`](https://github.com/donnyboy72/rerun/blob/main/crates/store/re_entity_db/src/entity_db.rs) supplies timeline metadata and query-facing storage.

## Architectural Concern

The `App` type in [`command_handling.rs`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer/src/app/command_handling.rs) is an architectural pressure point because command coordination is concentrated in one large implementation file. At the reviewed revision the file is about 1,940 lines long and handles time control, loading data sources, screenshots, open/import actions, recording commands, saving, navigation, closing recordings, clipboard work, and Viewer reset behavior. Its imports and dependencies reach across data sources, entity storage, logging, rendering, panels, view classes, and UI concerns. This weakens separation of concerns: a change to one workflow can require understanding a broad controller, tests need more surrounding state, and the coordinator becomes harder to change independently.

```rust
match cmd {
    SystemCommand::TimeControlCommands { .. } => { /* time and blueprint coordination */ }
    SystemCommand::LoadDataSource(data_source) => {
        self.load_data_source(store_hub, egui_ctx, &data_source);
    }
    SystemCommand::ResetViewer => self.reset_viewer(store_hub, egui_ctx),
    // many additional command families
}
```

## GRASP Findings

### Information Expert Applied Well

`EntityDb` is a strong Information Expert. It owns the recording's `StorageEngine`, entity paths, timeline metadata, manifest index, and ingestion statistics, and its methods answer recording-specific queries such as `timelines`, `time_range_for`, and `latest_at`. Giving these operations to `EntityDb` keeps knowledge about stored recording state with the object that has the required information.

```rust
pub struct EntityDb {
    store_id: StoreId,
    rrd_manifest_index: RrdManifestIndex,
    entity_paths: BTreeSet<EntityPath>,
    data_meta_per_timeline: DataMetaPerTimeline,
    storage_engine: StorageEngine,
    stats: IngestionStatistics,
}
```

Source: [`crates/store/re_entity_db/src/entity_db.rs`](https://github.com/donnyboy72/rerun/blob/main/crates/store/re_entity_db/src/entity_db.rs).

### Polymorphism Applied Well

The `ViewClass` trait is a strong use of Polymorphism. The Viewer registers spatial, tensor, text, graph, map, and time-series view implementations through one interface, while each concrete view decides its display name, help, state, layout priority, systems, queries, rendering, and interactions. This lets the Viewer add a view type without putting a large type switch into the central application.

```rust
pub trait ViewClass: Send + Sync {
    fn identifier() -> ViewClassIdentifier where Self: Sized;
    fn display_name(&self) -> &'static str;
    fn on_register(&self, system_registry: &mut ViewSystemRegistrator<'_>)
        -> Result<(), ViewClassRegistryError>;
    fn new_state(&self) -> Box<dyn ViewState>;
}
```

Source: [`crates/viewer/re_viewer_context/src/view/view_class.rs`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer_context/src/view/view_class.rs).

### High Cohesion Violated

`App` command handling is a High Cohesion violation and risks becoming a bloated Controller. The same implementation coordinates unrelated command families and directly knows about `StoreHub`, `EntityDb`, data sources, UI state, navigation, time control, screenshots, saving, and clipboard behavior. Splitting these responsibilities into focused command handlers would reduce the number of reasons this module changes and make individual workflows easier to test.

```rust
impl App {
    fn run_system_command(...) { /* storage, navigation, and time commands */ }
    fn run_ui_command(...) { /* open, import, save, and UI commands */ }
    fn run_recording_command(...) { /* recording actions */ }
    fn reset_viewer(...) { /* reset orchestration */ }
    fn close_recording_or_table(...) { /* close and navigation logic */ }
}
```

Source: [`crates/viewer/re_viewer/src/app/command_handling.rs`](https://github.com/donnyboy72/rerun/blob/main/crates/viewer/re_viewer/src/app/command_handling.rs).

## AI Use Log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-09-29 | OpenAI Codex | Read the assignment, inspected the Rerun checkout, traced dependencies and two object-level operations, and drafted the architecture description, Mermaid diagrams, concern, and GRASP findings. | Rendered and visually inspected all four assignment pages. Checked directory boundaries and crate dependencies in the root, SDK, storage, and Viewer manifests. Traced logging through `_log.py`, `python_bridge.rs`, and native `recording_stream.rs`. Traced time-control handling through `command_handling.rs`, `StoreHub`, `TimeControl`, and `EntityDb`. Opened every class, trait, method, and code excerpt named on this page. Confirmed no implementation files were staged. |
| 2026-10-02 | OpenAI Codex | Helped prepare a simple 90-second presentation by summarizing the four architectural layers, explaining the Move Time Cursor interaction diagram, and simplifying the architectural concern and proposed solution. | Compared the presentation notes with the existing Logical Architecture wiki page and verified that `App`, `StoreHub`, `TimeControl`, `EntityDb`, and `ViewerEventDispatcher` match the objects shown in the interaction diagram. |
