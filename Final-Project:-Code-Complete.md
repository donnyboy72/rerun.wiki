# Final Project: Code Complete

This fork implements [Rerun issue #12953](https://github.com/rerun-io/rerun/issues/12953): collapse and expand directed graph subtrees, show the hidden-node count, and restore collapse state through blueprints.
No pull request or upstream issue is being created.

The earlier [image region inspector project report](Image-Region-Inspector-Code-Complete) is preserved separately.

## 1. Feature and acceptance criteria

- A directed node with outgoing descendants has a disclosure control.
- Collapse hides reachable descendants and incident edges before layout and picking; shared descendants are hidden even if an expanded branch points to them.
- The plus badge counts unique hidden descendants, excluding its own anchor and duplicate paths.
- Expansion respects other collapse flags; Expand all recovers nested or mutually hidden controls.
- Native blueprint persistence and blueprint export/import restore state; undirected graphs remain unchanged.
- Approximately 1,300 fixed-position nodes with all forces disabled can be inspected without modifying the recording.

Branch: [feature/graph-subtree-collapse](https://github.com/donnyboy72/rerun/tree/feature/graph-subtree-collapse).
Design: [docs/DESIGN.md](https://github.com/donnyboy72/rerun/blob/feature/graph-subtree-collapse/docs/DESIGN.md).
Review description: [docs/PR.md](https://github.com/donnyboy72/rerun/blob/feature/graph-subtree-collapse/docs/PR.md).
AI assistance: [AI use log](https://github.com/donnyboy72/rerun/blob/feature/graph-subtree-collapse/docs/AI-Use-Log.md).

## 2. Architecture and design decisions

The presentation layer owns this feature; ingestion and recorded graph data are unchanged.
The earlier [logical architecture diagram](Logical-Architecture#logical-architecture-diagram) is marked with the changed Graph View and blueprint components.
The graph model is the GRASP Information Expert for reachability, the existing ViewClass remains the Controller, and UI/persistence reuse the existing boundaries.

Session-only state was rejected because it cannot survive reopening.
Persisting instance indices was rejected because reordered input batches would change their meaning.
The selected blueprint property stores entity-qualified original node strings and resolves them through existing graph IDs.
The user rejected preserving shared descendants through expanded branches and selected literal outgoing reachability.
Cycles use iterative traversal and a visited set; Expand all handles overlapping cycle anchors.

| Existing area changed | Why | Design effect |
| --- | --- | --- |
| Graph model and layout request | Remove hidden nodes and incident edges before layout | Keeps rendered geometry, bounds, simulation, and picking consistent |
| Node visualizer output | Retain the original graph-node string alongside its existing ID | Enables stable blueprint references without relying on batch order |
| UI drawing and view orchestration | Add disclosure controls/counts and save edits through ViewProperty | Reuses existing interactions and command/persistence flow; adds view-orchestration complexity |
| Blueprint definitions and generated bindings | Expose GraphCollapse consistently across SDK languages | Additive public configuration; old blueprints remain expanded by default |

Security follows the earlier [analysis](Security-Analysis): Viewer availability is the relevant asset, and recordings/blueprints cross the existing untrusted-data boundary.
No new network entry point or filesystem destination is introduced; iterative traversal avoids recursion overflow.
Automatic browser persistence remains outside scope because the host Viewer does not implement it.

### System diagram: graph collapse data flow

This expands the marked presentation-layer components in the earlier logical architecture diagram.
Solid arrows show data or interaction flow; dashed arrows show build-time generation.
The recording remains unchanged: visibility is derived before layout, while collapse flags are stored in the separate blueprint.

```mermaid
flowchart TB
    User[Viewer user]
    Recording[(Recording store: nodes and edges)]
    Blueprint[(Blueprint store: saved collapse flags)]
    subgraph GraphView[Graph View presentation]
        Visualizers[Node and edge visualizers]
        Controller[GraphView: coordinate frame and interactions]
        Model[Graph and GraphVisibility: reachability and filtering]
        Layout[LayoutRequest and existing layout provider]
        Drawing[Shared node drawing: collapse button and hidden count]
        Interaction[GraphInteraction: toggled node IDs]
    end
    Property[Existing ViewProperty and blueprint commands]
    Definitions[Blueprint source definitions]
    Generated[Generated Rust, Python and C++ bindings]
    Recording --> Visualizers
    Visualizers --> Controller
    Blueprint --> Property
    Property -->|Read saved entity and node references| Controller
    Controller -->|Topology and collapsed IDs| Model
    Model -->|Visible nodes and edges| Layout
    Layout -->|Node and edge geometry| Drawing
    Model -->|Disclosure state and hidden counts| Drawing
    User -->|Collapse, expand or Expand all| Drawing
    Drawing --> Interaction
    Interaction --> Controller
    Controller -->|Save updated references or clear flags| Property
    Property --> Blueprint
    Definitions -.-> Generated
    Generated -.-> Property
```

Native reopening and blueprint export/import reuse the existing blueprint lifecycle.
The same shared drawing path handles explicit and implicit nodes; their tooltips and selection behavior remain distinct.

### Class diagram: responsibilities and relationships

This is a focused UML view of the Rust types, not a complete listing of their fields or generated methods.
Collection element types are shown without Rust generic syntax for readability.
GraphVisibility owns one disclosure-state map after the cleanup; GraphInteraction is a per-frame result, not persistent state.

```mermaid
classDiagram
    class ViewClass {
        <<trait>>
    }
    class GraphView {
        +ui()
    }
    class Graph {
        -entity: EntityPath
        -nodes: Node collection
        -edges: EdgeTemplate collection
        -visibility: GraphVisibility
        +collapse(collapsed)
        +collapse_control(node)
        +node_size(node)
        +node_position(node)
    }
    class Node {
        <<enum>>
        Explicit
        Implicit
        +id()
        +graph_node()
        +label()
    }
    class NodeInstance {
        +id: NodeId
        +graph_node: GraphNode
    }
    class GraphVisibility {
        -hidden: NodeId set
        -controls: NodeId to collapsed flag and count
        +new(nodes, edges, collapsed)
        +is_visible(node)
        +control(node)
    }
    class GraphInteraction {
        +hover_click_item
        +toggled_nodes: NodeId collection
    }
    class LayoutRequest {
        +from_graphs(graphs)
    }
    class ViewProperty {
        +component_array_or_empty()
        +save_blueprint_component()
    }
    class GraphCollapse {
        +collapsed_nodes: optional component batch
    }
    class CollapsedGraphNode {
        +node: GraphNodeReference
    }
    class GraphNodeReference {
        +entity_path: EntityPath
        +node_id: Utf8
    }
    ViewClass <|.. GraphView : implements
    GraphView ..> Graph : builds and filters
    GraphView ..> LayoutRequest : requests layout
    GraphView ..> GraphInteraction : consumes UI result
    GraphView ..> ViewProperty : reads and saves flags
    GraphView ..> GraphCollapse : selects property schema
    Graph "1" *-- "1" GraphVisibility
    Graph "1" *-- "0..*" Node
    Node *-- NodeInstance : explicit variant
    LayoutRequest ..> Graph : consumes visible geometry
    ViewProperty ..> GraphCollapse : accesses blueprint components
    GraphCollapse "1" --> "0..*" CollapsedGraphNode : serialized batch
    CollapsedGraphNode "1" *-- "1" GraphNodeReference
```

GraphVisibility is the Information Expert for reachability; GraphView acts as the Controller.
ViewProperty provides indirection to the existing blueprint persistence flow.
The generated schema types preserve stable entity-qualified node strings, while graph operations use existing NodeId values.

### Sequence diagram: collapse, expand, and restore

The UI reports a toggle during drawing; GraphView saves it through the existing blueprint command flow.
The next frame derives visibility from the updated flags rather than editing the recording.

```mermaid
sequenceDiagram
    actor User
    participant Drawing as Graph drawing
    participant Interaction as GraphInteraction
    participant View as GraphView
    participant Property as ViewProperty / blueprint commands
    participant Store as Blueprint store
    participant Model as Graph / GraphVisibility
    participant Layout as Layout provider
    participant Host as Native Viewer lifecycle

    User->>Drawing: Click collapse beside node A
    Drawing->>Interaction: Record A in toggled_nodes
    View->>Interaction: Read frame interaction result
    View->>Property: Save entity-qualified reference for A
    Property->>Store: Apply queued blueprint update
    Note over View,Store: Request repaint; updated state is read next frame
    View->>Property: Read collapsed node references
    Property->>Store: Query GraphCollapse property
    Store-->>View: Saved references
    View->>Model: Filter current graph using collapsed IDs
    Model->>Model: Traverse outgoing edges with visited set
    Model-->>View: Visible graph and unique hidden counts
    View->>Layout: Request layout of visible nodes and edges
    Layout-->>Drawing: Geometry
    Drawing-->>User: Show A with +N; hide descendants

    alt Expand A
        User->>Drawing: Click +N
        Drawing->>Interaction: Record A in toggled_nodes
        View->>Property: Remove matching reference for A
    else Expand all
        User->>View: Click Expand all toolbar button
        View->>Property: Save empty collapse reference list
    end
    Property->>Store: Apply queued blueprint update
    Note over View,Model: Next frame recomputes visibility; expanding A retains other flags

    User->>Host: Quit normally with persistence enabled
    Host->>Store: Persist active blueprint using existing lifecycle
    User->>Host: Reopen same recording
    Host->>Store: Restore matching saved blueprint
    View->>Property: Read restored collapse references
    Property->>Store: Query GraphCollapse property
    Store-->>View: Restored references
    View->>Model: Derive visibility for current topology
    Note over Host,Store: Direct recording identity must match; an explicitly activated replacement blueprint overrides saved settings
```

Native persistence follows the host conditions documented in the demonstration section; blueprint export/import is another supported restoration path.

## 3. Project rules followed

The repository says “Never edit generated files directly”; definitions were edited and bindings regenerated with the project code generator.
AGENTS.md says to use cargo nextest, run rs-fmt, and provide visual evidence for UI changes.
CONTRIBUTING.md encourages “small, short-lived branches”; work is isolated from main and commit subjects match recent imperative-style history.
CODE_STYLE.md says “We prefer Rust” and “Avoid unwrap, expect etc.”; production traversal and persistence do not add panic paths.
No explicit CLA or DCO requirement was found in the contribution guide or templates.
The changelog uses the current feature template; documentation is limited to required assignment files, a short usage section, and a blueprint example.

## 4. Verification

The native build, rs-fmt, Clippy with warnings denied, repository lint, Python example lint/formatting, codegen consistency, and git diff --check passed.

Final focused verification, without snapshot-update flags:

```sh
pixi run cargo nextest run --workspace --all-targets --all-features --no-fail-fast -E 'package(re_view_graph) | package(re_sdk_types) | package(re_viewport_blueprint) | test(test_all_components_ui_as_list_items) | test(mistakes_name_where_they_are_and_what_was_expected) | test(all_component_fallbacks)'
```

```text
Summary [   2.142s] 165 tests run: 165 passed, 3317 skipped
```

The checks include graph unit tests, real-pointer collapse, accessibility-driven expansion, SDK path normalization, blueprint serialization/reload into fresh state, SDK type serialization, component UI references, and all-component fallbacks.
Earlier supporting-crate run: 145 tests passed.

The full workspace command was also attempted:

```sh
pixi run cargo nextest run --workspace --all-targets --all-features --no-fail-fast
```

```text
Summary [ 126.307s] 3479 tests run: 3434 passed, 45 failed, 3 skipped
```

**The full suite is not green.**
Four feature-associated snapshot failures were fixed after that run and pass in the focused verification.
Other failures, including rendering comparisons and the version-update logging test, remain unresolved; no clean baseline comparison was made, so they are not claimed to be pre-existing.
This leaves the rubric's full-suite requirement unmet.

Full-run failure list (the four subsequently fixed cases are marked):

- `re_arrow_json from_json::tests::mistakes_name_where_they_are_and_what_was_expected` — fixed and reverified
- `re_component_ui::test_all_components_ui test_all_components_ui_as_list_items` — fixed and reverified
- `re_dataframe_ui re_table_utils::tests::columns_menu_filtered_snapshot`
- `re_integration_test::inspection datasets::start_with_segment_fragment_url`
- `re_integration_test::integration blueprint_context_menu_test::test_blueprint_tree_context_menu`
- `re_integration_test::integration container_context_menu_test::test_context_menu_invalid_sub_container`
- `re_integration_test::integration check_focus_test::test_check_focus`
- `re_integration_test::integration container_context_menu_test::test_context_menu_multi_selection`
- `re_integration_test::integration drop_stream_to_view::test_drop_multiple_streams_to_view`
- `re_integration_test::integration deselect_on_escape::test_deselect_on_escape`
- `re_integration_test::integration internal_catalog::internal_catalog_load_rrd`
- `re_integration_test::integration multi_container_test::test_add_container_from_blueprint_panel_menu`
- `re_integration_test::integration multi_container_test::test_add_container_from_selection_panel`
- `re_integration_test::integration multi_container_test::test_drag_view_to_other_view_bottom`
- `re_integration_test::integration multi_container_test::test_drag_view_to_other_view_center`
- `re_integration_test::integration multi_container_test::test_drag_view_to_other_view_left`
- `re_integration_test::integration multi_container_test::test_drag_view_to_other_view_right`
- `re_integration_test::integration multi_container_test::test_drag_view_to_other_view_top`
- `re_integration_test::integration multi_container_test::test_multi_change_container_type`
- `re_integration_test::integration no_blueprint_test::test_no_blueprint_from_sdk`
- `re_integration_test::integration multi_container_test::test_multi_container_deep_nested`
- `re_integration_test::integration multi_container_test::test_multi_container_drag_container`
- `re_integration_test::integration multi_container_test::test_multi_container_drag_single_view`
- `re_integration_test::integration multi_container_test::test_simplify_root_hierarchy`
- `re_integration_test::integration multi_container_test::test_simplify_container_hierarchy`
- `re_integration_test::integration multi_container_test::test_resize_view_horizontal`
- `re_integration_test::integration origin_heuristics_test::test_origin_camera_2d`
- `re_integration_test::integration multi_container_test::test_resize_view_vertical`
- `re_integration_test::integration origin_heuristics_test::test_origin_keypoint_3d`
- `re_integration_test::integration origin_heuristics_test::test_origin_root_2d`
- `re_integration_test::integration origin_heuristics_test::test_origin_world_2d`
- `re_integration_test::integration origin_heuristics_test::test_origin_root_3d`
- `re_integration_test::integration state_timeline_hover_highlight::test_state_phase_hover_propagates_to_time_series`
- `re_integration_test::integration source_component_test::test_source_component_dropdown`
- `re_integration_test::integration view_visualizers_test::test_view_visualizers_section`
- `re_integration_test::integration visualizer_instruction_errors_test::series_count_exceeds_max`
- `re_integration_test::integration rrd_bw_compat_test::test_old_rrds_in_current_viewer`
- `re_view_graph::basic collapse_controls_save_state_and_expand_all_clears_it` — fixed and reverified
- `re_view_spatial::integration partial_view_visibility::test_partial_view_visibility_2d`
- `re_view_spatial::integration voxel_grid_map::test_voxel_grid_map_transparent_opacity_snapshot`
- `re_view_spatial::integration volume_3d::test_volume_3d_snapshot`
- `re_view_time_series::integration basic::test_default_aggregation_on_dense_series`
- `re_view_time_series::integration interpolation::test_interpolation_modes`
- `re_viewer version_check::tests::check_for_new_version_fetches_and_logs_an_update`
- `re_viewer::integration all_component_fallbacks::test_all_component_fallbacks` — fixed and reverified
The restricted sandbox cannot initialize a graphics adapter, so rendering tests are run with local GPU access.

## 5. Demonstration

Before, using the original Viewer build:

![Original Viewer interaction](assets/graph-collapse-before.gif)

[Before MP4](assets/graph-collapse-before.mp4)

After, using the implemented native Viewer:

![Collapse Sense and Plan then expand all](assets/graph-collapse-after.gif)

[After MP4](assets/graph-collapse-after.mp4)

The small graph makes the control readable; the PyTrees stress recording contains 1,303 nodes and 1,302 directed edges.
It is a synthetic composition of 186 real upstream stewardship-demo subtrees, not a recording from deployed robot hardware.
Before/after media uses actual Viewer frames sampled at interaction steps and encoded as short animations.
The after recording shows Sense collapsing to +2, a second branch collapsing, and Expand all restoring the graph.

![Stress graph root with 1,302 hidden nodes](assets/graph-collapse-stress.png)

The live stress check collapsed all 1,302 descendants and expanded them again.
The final stress image replays the same node and edge data directly through the SDK to avoid catalog navigation during capture.

Native persistence was verified in a normal window with --persist-state and direct recording loading (Settings → Load files via Viewer catalog disabled temporarily).
After normal quit/reopen, Sense remained collapsed and its entity/node reference was present in the active blueprint.
The loader preference was restored afterward.
A recording that explicitly activates an embedded blueprint intentionally replaces saved settings; the standalone demos now send a default blueprint instead.
Headless mode does not run eframe's ordinary save hook, and fresh catalog imports have new dataset identities; no host persistence behavior was changed.

## 6. Self review

The implementation diff is reviewed against main, including generated schema changes.
Three changes resulting from review were:

1. Match parsed entity/node identity when expanding SDK-supplied paths without a leading slash, with a regression test.
2. Preserve the supplied label position while reserving layout space for its disclosure control.
3. Exercise a real pointer click using the scene-to-screen transform, in addition to accessibility-driven reload checks.

Native visual inspection also revealed that the scene background covered Expand all; its painting bounds were corrected to leave the toolbar visible.
The most likely reviewer objection is hiding shared descendants despite another incoming branch; that behavior follows the user's explicit choice and is stated in the help text and tests.

For the five-minute class demo, show collapse/expand and the saved state, explain the shared-descendant decision, and walk through filtering before layout as the most consequential existing-code change.
If starting again, validate scene-coordinate and toolbar interactions earlier in the native Viewer.
The student must review and present this work and submit the branch/wiki links on OAKS; no OAKS submission is performed by the assistant.
