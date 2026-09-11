## Build Notes

### Prerequisites

I built Rerun on an Apple Silicon Mac running macOS 26.6.2 (`arm64`). My development tools were:

- Pixi 0.80.0
- Rust compiler 1.96.0
- Cargo 1.96.0
- Git 2.50.1

Following build.md<br>
I installed Rust using `rustup`<br>
I installed Pixi using "brew install pixi" <br>
I ran "pixi run ensure=-yo3-build-cfg<br>
Finally run "pixi run rerun" to start viewer<br>
Build took about 45 minutes<br>

### Issues I ran into<br>

The .git directory still existed, so it was a valid clone. Git's index file was missing. The index is Git's internal record of which files should be checked out and staged. Thousands of tracked files appeared deleted, including pixi.toml and pyproject.toml.

### How I fixed issue<br>

git ls-files --deleted -z |
git \
  -c filter.lfs.process= \
  -c filter.lfs.smudge= \
  -c filter.lfs.required=false \
  restore \
  --source=HEAD \
  --worktree \
  --pathspec-from-file=- \
  --pathspec-file-nul



```bash
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```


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

The Observation gap is interesting because Rerun groups many observations into chunks instead of storing each one as a separate object. This is similar to Minecraft, where blocks are grouped into chunks so the game can load and render sections of the world efficiently. Rerun groups related data so it can process and display large recordings faster. A Rerun chunk groups data by entity, time, and component, while a Minecraft chunk groups blocks by their location in the world.<br>



## Two Iteration Paragraphs

```markdown
## Iteration in a Live Project

Rerun’s current development most closely resembles the **Construction phase**. Its main purpose and architecture already exist: the project has working SDKs, a Viewer, a data store, recording formats, and regular releases. Current work focuses on expanding and improving that established system. Recent commits in my clone include improved column settings, improved selection-panel navigation, faster video processing, dataset-interface work, refactoring, and Viewer bug fixes. The issue tracker similarly contains requests for new visualization features, performance improvements, additional SDK support, and corrections to existing behavior. Rerun also performs Transition work whenever it packages a release, but its continuing day-to-day development most resembles Construction because developers are iteratively adding and improving functionality in a mature system.

A single Rerun iteration generally starts with a focused issue, feature request, or performance problem. A developer implements the change and submits a pull request, where it receives code review and automated testing. Feedback may lead to additional commits before the change is merged into the main branch. Completed features, fixes, documentation changes, and performance improvements are later collected into a numbered release and described in its changelog. The commits leading to version 0.36.2 demonstrate this pattern: small changes involving the Viewer, storage, video handling, documentation, and developer tools were completed before the release changelog was added. Therefore, one iteration is usually a small cycle of selecting work, implementing it, testing it, reviewing it, and preparing it for inclusion in a release.