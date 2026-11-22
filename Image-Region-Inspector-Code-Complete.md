# Image Region Inspector: Code Complete

## Feature and acceptance criteria

Donavan requested an image region inspector for the CSCI 360 final project.
[Project branch](https://github.com/donnyboy72/rerun/tree/donnyboy72/image-region-inspector) · [Design](https://github.com/donnyboy72/rerun/blob/donnyboy72/image-region-inspector/docs/DESIGN.md) · [PR description file](https://github.com/donnyboy72/rerun/blob/donnyboy72/image-region-inspector/docs/PR.md).
No upstream issue, maintainer agreement, or pull request is claimed.

- Enable **Region** in a Viewer 2D image view and drag a rectangle.
- Inspect a magnified crop, width × height in image pixels, and half-open coordinate ranges.
- Snap outward to whole pixels, clamp at image edges, and support reverse drags.
- Keep the same selected pixels and aligned outline during pan and zoom, including in-plane image transforms.
- Disable Region to pan while retaining the crop; clear the crop to restore ordinary picking and pixel hover inspection.
- Keep state separate for each view and clear stale selections when the image disappears or changes resolution.
- Test geometry at unit level and drive the real spatial-view interaction with logged images at system level.

Scope excludes statistics, frame freezing, image editing/export, image planes outside z = 0, persisted blueprint regions, and SDK/recording-format changes.
The smallest coherent implementation reuses existing pickable image rectangles, per-view state, the shared image/view transforms, and the colormapped GPU rendering path.
Raw images and decoded PNG/JPEG/depth images use the same displayed-texture path; changing images follow the current frame.

For the rubric's five scope tests: existing spatial-view files change; the design rejects a separate CPU crop view with real architectural trade-offs; the public Viewer interface gains a control and gesture; unit and system tests cover different responsibilities; coordinate mapping, gesture ownership, texture rendering, and state lifetime need joint review.
The five-minute review criterion is a scope judgment for the instructor, not a measured review time.

## Design before implementation

[Initial design commit a7ca4331cc](https://github.com/donnyboy72/rerun/commit/a7ca4331cc) preceded implementation.
It records acceptance criteria, exclusions, chosen transient-state/GPU-crop design, rejected separate CPU crop viewer and screen-coordinate representation, coupling, GRASP principles, security, and backward compatibility.
Its marked diagram adapts the earlier local `Logical-Architecture.md` coursework diagram, retaining layers and dependency direction while updating crate paths.
Security analysis reuses the earlier coursework's crossing 5 (decoded data into the store/Viewer), recording confidentiality, and Viewer analysis availability terminology.
No new network entry point, parser, export destination, or principal is introduced.
Finite/invertible transforms, clipped bounds, texture reuse, and bounded preview size address input validity and allocation risk.

The existing immediate-mode view architecture and `ViewClass` title-bar hook determine integration.
The spatial view is the GRASP Controller, pickable rectangles remain the Information Expert, and a private region module keeps selection geometry/lifetime/presentation cohesive.
A separate command hierarchy or crop data pipeline would add coupling without another required lifecycle.

## Project rules followed and limitations

From `CONTRIBUTING.md`:

> We use [Trunk Based Development](https://trunkbaseddevelopment.com/), which means we encourage small, short-lived branches.

> Don't PR from your own `main` branch — it makes it hard for reviewers to add fixes.

> Before pushing, always run `pixi run fast-lint`.

From `CODE_STYLE.md`:

> Keep items private by default, and make only the intended API `pub`.

> Before writing a helper, look for an existing one in this repo or in a dependency we maintain (egui, emath, quiver, …).

From `TESTING.md`:

> Test behavior that could plausibly break.

The guide specifies no mandatory branch/commit prefix; existing personal namespaces and descriptive subjects informed `donnyboy72/image-region-inspector` and focused imperative commits.
No DCO sign-off or CLA requirement was found in the inspected contribution guide/configuration; no agreement was signed.
The fork owner and authenticated GitHub account were verified as `donnyboy72`; the upstream parent is `rerun-io/rerun`.
Only the fork branch and fork wiki are publishing targets.
The PR template's Related/What sections and agent disclosure appear in `docs/PR.md`.
No PR, upstream issue, maintainer message, or OAKS submission was made.

Rust naming/imports/error handling and existing test harnesses were reused; no new dependency, generated source, debug print, build output, or editor artifact is included.
Markdown uses one sentence per source line and normal UI casing as required by the root design guide.
Documentation updates are limited to the required design and PR files, existing Viewer reference/help, and the expected changeset.
The changeset template requires visual features to use permanent website assets and prohibits GitHub-hosted assets.
The assignment recordings are accessible from this fork wiki, but no Rerun website-media publishing access was available; a named changeset TODO explicitly blocks release until that convention is satisfied.

## Changes to existing code and design effect

`ui_2d.rs` routes drag ownership and draws the outline/crop after the scene.
This retains one spatial-view controller but adds interaction branches that require regression review.
`ui.rs` stores and clones transient state per view, improving cohesion compared with global selection storage.
`view_2d.rs` uses the title-bar hook and requests repaint when image availability changes; empty non-image views retain their original controls.
`lib.rs` registers the private module; integration registration and 2D help expose the feature through existing mechanisms.
Storage, SDK logging, blueprint schemas, shaders, and image decoding are unchanged.
Adding a private field to exported `SpatialViewState` affects external Rust callers constructing it with struct literals; default construction remains available.
Selection identity is entity plus resolution, so multiple simultaneous representations/time samples of one entity deserve reviewer attention.

## Self review and honest design revisions

The source/documentation diff was read top to bottom using `git diff main...donnyboy72/image-region-inspector`; PNG references were inspected visually.
Three concrete changes resulting from that review:

1. Reject nonfinite affine determinants, including overflow from finite basis vectors, and add a regression assertion.
2. Restrict direct affine mapping to image planes at z = 0, rejecting translated/tilted planes affected by perspective projection.
3. Replace fit-to-window scaling with five UI points per texel plus scrolling, so large selections stay magnified.

The likely reviewer objection is interaction ownership: ordinary entity picking/pixel hover is suppressed while Region mode or a retained region is active.
One owner avoids simultaneous pan, entity drag, hover magnification, and rectangle selection; mode off restores pan, and Clear restores ordinary inspection.
Native testing exposed interference from the old hover inspector after disabling Region; the follow-up fixed ownership and added a rendered post-navigation snapshot rather than checking labels alone.
The private field on exported spatial-view state is another explicit source-compatibility trade-off.
If starting again, an initial native navigation check and format audit would precede broader test runs; a general interaction-mode abstraction would only be justified if more tools need it.

The original format restriction rejected the internal `Video` source variant, but encoded still/depth images use that variant too.
Inspection now accepts non-placeholder displayed textures, and a decoded PNG system test covers the correction without adding playback features.
The first full-suite run exposed Region controls in empty views; the final condition restricts availability to image views or an already-enabled mode.
Nine whole-Viewer golden images were refreshed only in the actual rendered image-view title-bar bands, preserving unrelated rendering differences outside those bands.

## Testing evidence

Commands run from the repository root using the configured Pixi environments.
Graphics checks required access outside the restricted sandbox after an initial `No graphics adapter found!` result.
Git LFS test fixtures were fetched from the fork; missing assets and pointer checkouts were checked before interpreting full-suite failures.

| Command | Actual result |
| --- | --- |
| `pixi run rerun-build` | Baseline and feature builds completed with `Finished dev profile [optimized] target(s)`. |
| `pixi run rs-fmt` | Completed successfully. |
| `pixi run cargo clippy -p re_view_spatial --all-features --all-targets -- -D warnings` | Passed with warnings denied. |
| Focused nextest command below | `Summary [0.828s] 6 tests run: 6 passed, 135 skipped`. |
| `pixi run cargo nextest run --all-features --no-fail-fast -p re_view_spatial` | `141 tests run: 138 passed (1 leaky), 3 failed, 0 skipped`. |
| `pixi run py-test-no-build` | `1558 passed, 9 skipped in 135.33s`; `39 snapshots passed`. Existing SDK environment, no SDK rebuild. |
| `pixi run -e cpp cpp-test` | CMake failed before running tests: `Could NOT find Threads (missing: Threads_FOUND)`. Configured linker rejected Xcode SDK `.tbd` files with `unknown architecture`, leaving pthread symbols unresolved. |

```sh
pixi run cargo nextest run --all-features --no-fail-fast -p re_view_spatial -j 1 -E 'test(image_region) | test(ui_2d::test_help_view)'
```

Three geometry tests cover snapping/reverse drags, clipping/empty/invalid input, and affine image-coordinate round trips under pan/zoom, including singular and overflow rejection.
Two system tests log the same pixels as raw RGB and asynchronously decoded PNG, click the real title-bar control, drag through the spatial view, check 40 × 30 pixels and `x [20, 60), y [20, 50)`, inspect rendered references before and after pan/zoom, and clear the crop.
The sixth focused test covers the updated 2D help.
An earlier concurrent focused run reported one leaky process; the final single-worker focused run passed without that annotation.
The affected-suite leak annotation was on an existing eye test; its cause is not attributed to this feature.

All three affected-crate failures were reproduced on unchanged `main` (`151102da35b14cd3c4c46040c27478c438229aa9`):

- `partial_view_visibility::test_partial_view_visibility_2d`: 1,024 differing pixels on checkerboard edges.
- `voxel_grid_map::test_voxel_grid_map_transparent_opacity_snapshot`: 59 differing pixels.
- `volume_3d::test_volume_3d_snapshot`: 1,994 differing pixels.

A representative unchanged-baseline run used the same full-workspace options with an expression selecting these three plus dataframe columns-menu, time-series interpolation/aggregation, version-check, blueprint context-menu, backward-compatibility recordings, mixed-view heuristics, and image-origin tests.
Its actual output was `11 tests run: 2 passed, 9 failed, 3459 skipped`.
Mixed-view and image-origin checks passed on baseline; their intentional Region header references were updated.
The other nine selected checks failed on baseline, including the same three spatial raster counts, two differing columns-menu pixels, and the same version-check expected-log assertion.
This sample does not prove every full-suite failure is pre-existing; remaining failures are not assigned an unverified cause.
References outside intended feature/help/header changes were preserved.

Final complete Rust workspace command and its summary/failure output:

```sh
pixi run cargo nextest run --all-targets --all-features --no-fail-fast
```

```text
Summary [ 147.786s] 3472 tests run: 3431 passed, 41 failed, 3 skipped
        FAIL [   0.666s] ( 645/3472) re_dataframe_ui re_table_utils::tests::columns_menu_filtered_snapshot
        FAIL [   3.412s] (1209/3472) re_integration_test::inspection datasets::start_with_segment_fragment_url
        FAIL [   3.802s] (1244/3472) re_integration_test::integration blueprint_context_menu_test::test_blueprint_tree_context_menu
        FAIL [   3.051s] (1245/3472) re_integration_test::integration container_context_menu_test::test_context_menu_invalid_sub_container
        FAIL [   3.909s] (1248/3472) re_integration_test::integration check_focus_test::test_check_focus
        FAIL [   3.757s] (1250/3472) re_integration_test::integration container_context_menu_test::test_context_menu_multi_selection
        FAIL [   3.650s] (1258/3472) re_integration_test::integration deselect_on_escape::test_deselect_on_escape
        FAIL [   2.858s] (1261/3472) re_integration_test::integration drop_stream_to_view::test_drop_multiple_streams_to_view
        FAIL [   2.253s] (1264/3472) re_integration_test::integration internal_catalog::internal_catalog_load_rrd
        FAIL [   2.700s] (1265/3472) re_integration_test::integration multi_container_test::test_add_container_from_blueprint_panel_menu
        FAIL [   2.815s] (1266/3472) re_integration_test::integration multi_container_test::test_drag_view_to_other_view_bottom
        FAIL [   2.883s] (1267/3472) re_integration_test::integration multi_container_test::test_add_container_from_selection_panel
        FAIL [   2.809s] (1268/3472) re_integration_test::integration multi_container_test::test_drag_view_to_other_view_center
        FAIL [   2.770s] (1269/3472) re_integration_test::integration multi_container_test::test_drag_view_to_other_view_left
        FAIL [   2.750s] (1270/3472) re_integration_test::integration multi_container_test::test_drag_view_to_other_view_top
        FAIL [   2.851s] (1271/3472) re_integration_test::integration multi_container_test::test_drag_view_to_other_view_right
        FAIL [   3.004s] (1272/3472) re_integration_test::integration multi_container_test::test_multi_change_container_type
        FAIL [   3.743s] (1273/3472) re_integration_test::integration multi_container_test::test_multi_container_drag_container
        FAIL [   4.393s] (1274/3472) re_integration_test::integration multi_container_test::test_multi_container_deep_nested
        FAIL [   2.346s] (1275/3472) re_integration_test::integration no_blueprint_test::test_no_blueprint_from_sdk
        FAIL [   2.812s] (1276/3472) re_integration_test::integration multi_container_test::test_resize_view_horizontal
        FAIL [   2.756s] (1277/3472) re_integration_test::integration multi_container_test::test_simplify_container_hierarchy
        FAIL [   2.690s] (1278/3472) re_integration_test::integration multi_container_test::test_simplify_root_hierarchy
        FAIL [   2.947s] (1279/3472) re_integration_test::integration multi_container_test::test_resize_view_vertical
        FAIL [   2.544s] (1280/3472) re_integration_test::integration origin_heuristics_test::test_origin_camera_2d
        FAIL [   3.377s] (1281/3472) re_integration_test::integration multi_container_test::test_multi_container_drag_single_view
        FAIL [   2.796s] (1291/3472) re_integration_test::integration origin_heuristics_test::test_origin_keypoint_3d
        FAIL [   2.827s] (1292/3472) re_integration_test::integration origin_heuristics_test::test_origin_root_2d
        FAIL [   2.967s] (1293/3472) re_integration_test::integration origin_heuristics_test::test_origin_root_3d
        FAIL [   2.964s] (1294/3472) re_integration_test::integration origin_heuristics_test::test_origin_world_2d
        FAIL [   2.301s] (1298/3472) re_integration_test::integration state_timeline_hover_highlight::test_state_phase_hover_propagates_to_time_series
        FAIL [   4.134s] (1302/3472) re_integration_test::integration source_component_test::test_source_component_dropdown
        FAIL [   2.768s] (1315/3472) re_integration_test::integration view_visualizers_test::test_view_visualizers_section
        FAIL [   2.271s] (1398/3472) re_integration_test::integration visualizer_instruction_errors_test::series_count_exceeds_max
        FAIL [  22.660s] (1729/3472) re_integration_test::integration rrd_bw_compat_test::test_old_rrds_in_current_viewer
        FAIL [   1.167s] (2998/3472) re_view_spatial::integration partial_view_visibility::test_partial_view_visibility_2d
        FAIL [   0.969s] (3097/3472) re_view_spatial::integration volume_3d::test_volume_3d_snapshot
        FAIL [   1.160s] (3103/3472) re_view_spatial::integration voxel_grid_map::test_voxel_grid_map_transparent_opacity_snapshot
        FAIL [   3.632s] (3245/3472) re_view_time_series::integration basic::test_default_aggregation_on_dense_series
        FAIL [   1.342s] (3268/3472) re_view_time_series::integration interpolation::test_interpolation_modes
        FAIL [   0.851s] (3292/3472) re_viewer version_check::tests::check_for_new_version_fetches_and_logs_an_update
error: test run failed
```

The seven remaining backward-compatibility image differences now exactly match the counts observed on baseline: animated URDF 215, ARKit 313, DICOM 119, nuScenes 168, photogrammetry 12,178, RGB-D 376, and segmentation 157.
The mixed-view, image-origin, object-tracking, and structure-from-motion checks no longer fail on the intentional header additions.
The final workspace run also passed both new interaction tests and all three geometry tests.
No claim is made that all 41 failing tests were baseline-verified.

The final native rebuild also completed successfully in 1m 14s.

Final formatting and lint commands:

```text
pixi run cargo fmt --all -- --check
(exit 0, no output)
pixi run fast-lint
fast-lint(INFO): All lints passed in 12.70s
pixi run mdlint --glob 'docs/[DP]*.md'
No problems found
```

Fast lint checked the staged project diff, including required PR documentation, codegen, and snapshot references.
An earlier final lint attempt caught a demo application ID lacking the required `rerun_example_` prefix; it was corrected before the successful run.
Changed Viewer-reference and changeset Markdown were also checked successfully.


The rubric requirement that the entire existing suite pass is **unmet**.
The C++ suite did not execute; no success is claimed for it.
A broad Markdown lint also found an unchanged `docs/README.md` HTML example issue; checks of the changed Markdown files passed.

## Before and after demonstration

Both demonstrations load the identical saved 320 × 240 RGB checkerboard/gradient `.rrd` file in an 1100 × 760 Viewer window.
Its SHA-256 is `7e9e8ca6b239610c203af576f8b0fc3ac7ece071658306c734263cdbdea0d3ec`.
The reproduction snippet in `docs/PR.md` regenerates the pixel data without committing build artifacts.
The baseline was built from unchanged `main` (`151102da35`) and captured before feature implementation.
An initial launch forwarded to an unrelated running Viewer and was excluded; verified runs use separate local ports and temporary app bundles.

Native screen-capture attempts produced no usable frames, so these silent, low-frame-rate MP4/GIF recordings encode timestamped actual Viewer screenshots during real interactions.
No feature states were synthesized.
Idle waiting was trimmed from two real final capture segments: selection, then navigation/clear.
Native drag automation failed to deliver pointer motion in both builds; the user supplied the final drag while frames were captured.
The final crop showed **67 × 68 pixels**, `x [57, 124), y [53, 121)`.
With Region off, native panning moved image and outline together while retaining bounds/crop; Clear removed it and restored pixel hover inspection.
Zoom is verified by system tests; an independent native zoom result is not asserted.
The final MP4 is approximately 17.8 seconds at 1100 × 760; GIFs are smaller previews.

![Before: existing Viewer image interactions](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/image-region-before.gif)

[Before recording (MP4)](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/image-region-before.mp4).

![After: retained image region and magnified crop](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/image-region-after.gif)

[After recording (MP4)](https://raw.githubusercontent.com/wiki/donnyboy72/rerun/assets/image-region-after.mp4).

## AI Use Log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-11-18 | OpenAI Codex | Read the assignment DOCX directly, repository instructions/conventions, and earlier local architecture/security/testing coursework. Inspected existing image display, picking, transforms, state, and GPU crop rendering. Created the branch and committed design before feature code. Implemented code, tests, and required documentation. | Verified starting worktree and fork ownership, built/captured baseline first, ran geometry and graphics tests, inspected actual generated snapshots, reviewed the diff, and recorded revisions above. No student understanding or reflection is asserted on the student's behalf. |
| 2026-11-18, native validation | OpenAI Codex with user-supplied drag | Attempted native drag automation; after no pointer motion, requested manual selection. Observed the first 64 × 49 crop and found retained-outline interference. Fixed picking ownership and added a rendered post-navigation regression check. | User dragged again in the rebuilt final app; Codex observed 67 × 68 bounds, navigated and cleared the selection, and encoded actual Viewer frames. No automated native drag or independently confirmed native zoom is claimed. |
| 2026-11-18, final verification | OpenAI Codex | Audited encoded-image handling and empty-view UI, added PNG coverage, refreshed only intentional title-bar references, compared representative failures on unchanged main, prepared PR file/wiki, and published to the fork. | Reported actual unit/system/full-suite outputs and C++ limitation; retained unrelated failing references and explicitly identified unmet requirements. Final lint and remote publication results are recorded on this page. |

## Remaining requirements

Full existing-suite success is unmet; Rust failures and C++ configuration limitations are reported above.
The release changeset still needs permanent website-hosted visual media under the project's publishing convention.
The student must review/understand the work and deliver the rubric's five-minute in-class demonstration: show the feature, explain the design decision, walk through the interaction-routing diff, and describe what to change next time.
The in-class demonstration has not been performed by the assistant.
OAKS submission is intentionally left to the student as requested.
No extra-credit PR was opened.
