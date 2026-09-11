## Initial Domain Model

```mermaid
classDiagram
    class Analyst {
        role
    }

    class Recording {
        name
        creationTime
        description
    }

    class DataSource {
        name
        sourceKind
    }

    class ObservedSubject {
        name
        identifier
    }

    class Observation {
        timestamp
        value
        modality
    }

    class Timeline {
        name
        timeBasis
    }

    class View {
        name
        presentationKind
    }

    Analyst "0..*" -- "0..*" Recording : explores
    Recording "1" *-- "0..*" Observation : contains
    Recording "1" *-- "1..*" Timeline : organizes data on
    Recording "1" -- "0..*" View : is presented through
    DataSource "1" -- "0..*" Observation : produces
    ObservedSubject "1" -- "0..*" Observation : is described by
    Observation "0..*" -- "1..*" Timeline : occurs on
    View "0..*" -- "1..*" ObservedSubject : displays
```


## Representational Gap

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| Recording | `crates/store/re_sdk_types/src/archetypes/recording_info.rs`, struct `RecordingInfo`; `crates/top/re_sdk/src/recording_stream.rs`, struct `RecordingStream` | Partial match. `RecordingInfo` stores descriptive information about a recording, while `RecordingStream` handles sending its data. The conceptual Recording is therefore divided across multiple code structures. |
| Observation | `crates/store/re_chunk/src/chunk.rs`, structs `Chunk` and `ChunkComponents` | Poor match. The code does not represent each observation with one `Observation` class. Observations are divided into timeline values and component columns and grouped into chunks. This makes an individual observation harder to find and understand in the code, although the column-based design allows Rerun to process large amounts of data efficiently. |
| View | `crates/store/re_sdk_types/src/blueprint/archetypes/view_blueprint.rs`, struct `ViewBlueprint`; `crates/viewer/re_viewer_context/src/view/view_class.rs`, trait `ViewClass` | Partial match. `ViewBlueprint` stores a view’s configuration, while implementations of `ViewClass` control how different views behave. The domain concept is recognizable, but its configuration and behavior are separated in the code. |