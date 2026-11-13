# A7: Automated Testing

This assignment characterizes Rerun's native ingestion channels and now selects upstream issue #9211 for Part 3's Red, Green, Refactor cycle.
The previously completed Python SDK startup fix remains documented as earlier work.
The three primary Part 2 targets were selected after reviewing test locations across the Rust, C++, Python/notebook, and JavaScript/browser codebase.
No new features were added.

**Status:** the original four assignment commits and a supplemental A7-Tests commit are published in this fork's `main`, and the complete Python unit suite passes with **1,031 passed and 4 skipped**.
The broader Python SDK suite has **1,583 passed, 2 failed, and 16 skipped**; the same two headless Viewer failures reproduce in the matched baseline.
The complete affected Rust channel suite passes **16 tests**, including 12 new characterization cases.
**Revised Part 3 status:** upstream issue #9211 is selected, but its failing regression test, fix, and refactor have not been implemented.
No upstream PR or issue was opened.

## Scope and evidence

The code baseline is [`151102da35`](https://github.com/donnyboy72/rerun/tree/151102da35b14cd3c4c46040c27478c438229aa9).
The revised Part 2 implementation is [`d6501c09c5`](https://github.com/donnyboy72/rerun/tree/d6501c09c549e6df8da7a35c29499741e6a2c832); the original Red/Green/Refactor history remains intact.
Evidence links below use immutable commits rather than a moving branch.
The assignment is numbered 12, but its required commit prefixes and wiki title use **A7**.

Coverage was measured using coverage.py 7.17.2 with line and branch instrumentation in the existing Python 3.11.15 environment.
The measured source is `rerun_py/rerun_sdk/rerun`; Rust, C++, native bindings, and child-interpreter execution are outside that coverage denominator.
The entire multi-language workspace was not run.

## Part 1 Find the gaps

### Baseline coverage

| Python SDK coverage metric | Initial run | Matched baseline |
| --- | ---: | ---: |
| Line coverage | 71.79% | 74.54% |
| Branch coverage | 44.99% | 50.25% |
| coverage.py combined coverage | 67.84% | 70.97% |

Both columns measure existing code before the assignment changes.
The matched baseline is the comparison point for the final results in Testing Evolution.

The [initial coverage report](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/before-coverage.txt) recorded **71.79% line coverage and 44.99% branch coverage**.
That first run encountered blocked local sockets, Git LFS pointer files in place of test data, and an older system Viewer executable.
Its [complete output](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/before-tests.txt) is preserved rather than presented as a passing baseline.

After restoring fixtures and selecting the repository Viewer, a matched baseline measured **74.54% line coverage and 50.25% branch coverage**.
The matched before and after runs use the same repaired environment, so restoring fixtures is not counted as an improvement caused by the new tests.
The baseline uses the original parser and excludes the two new test files.

### Whether the number is trustworthy

Coverage establishes which statements and branches executed; it does not establish whether tests checked the results.
The new tests assert text, severity, entity paths, returned values, Arrow contents, routing arguments, exceptions, and subprocess output.
Mocks isolate external operations but cannot prove native transport works.
The remaining integration failures also prevent treating the percentage as evidence that the entire system works.

## Part 2 Characterize what exists

### Three existing methods with no pre-existing tests found

The selected items are the following **three individual methods**, not the classes that contain them.
Test absence was checked against the inherited baseline [`151102da35`](https://github.com/donnyboy72/rerun/tree/151102da35b14cd3c4c46040c27478c438229aa9), before this assignment added characterization tests.
The current fork now contains tests for these methods because writing those tests is the Part 2 deliverable.

| Existing method | Test inside its original source file? | Separate `.test`, `.test.*`, `.spec.*`, test module, or integration test found for this method? | Baseline evidence |
| --- | --- | --- | --- |
| `LogSender::flush_blocking` | No. The original `sender.rs` had no test functions or test module. | None found in the repository test-location and method-reference audit. Calls to other types' `flush_blocking` methods are not tests of this method. | [Original sender.rs](https://github.com/donnyboy72/rerun/blob/151102da35b14cd3c4c46040c27478c438229aa9/crates/store/re_log_channel/src/sender.rs). |
| `LogReceiver::recv_timeout` | No. The original `receiver.rs` had no test functions or test module. | None found for this receiver method. The existing `LogReceiverSet::recv_timeout` test exercises a different method. | [Original receiver.rs](https://github.com/donnyboy72/rerun/blob/151102da35b14cd3c4c46040c27478c438229aa9/crates/store/re_log_channel/src/receiver.rs). |
| `LogReceiverSet::remove_by_uri` | No test of this method. The file's existing `test_receive_set` tests other receiver-set operations and never calls `remove_by_uri`. | None found. Its baseline call sites are production Viewer source-disconnection controls, not test cases. | [Original receiver_set.rs and its existing inline test](https://github.com/donnyboy72/rerun/blob/151102da35b14cd3c4c46040c27478c438229aa9/crates/store/re_log_channel/src/receiver_set.rs#L218). |

The check included test-like filenames and directories as well as tests embedded inside production files; it was not based solely on whether a `.test` file existed.
Rust tests can be ordinary `#[test]` functions outside a `mod tests` block, so those were checked too.
The four pre-existing crate tests were inspected: three cover URL display and one covers receiver-set operations other than the selected methods.
The entire `LogReceiverSet` class is therefore **not** described as untested.
This source audit found no pre-existing test cases for the three named methods; it does not establish zero incidental execution through every possible end-to-end path.

### Codebase-wide search and existing test locations

Part 2 was reassessed across Rerun rather than limited to the ready-to-run Python environment.
The review checked source files, inline Rust tests, separate source test modules, crate integration directories, shared end-to-end tests, C++ Catch2 tests, Python/notebook tests, and JavaScript/browser integration code.
It used baseline `151102da35` so the assignment's own tests were not mistaken for pre-existing coverage.
This is a static inventory and focused candidate review, not a claim that every function was manually inspected or the entire project was executed under coverage.

The maintainer prefers Rust tests in the same production file under `#[cfg(test)] mod tests`, with a crate's `tests/` directory as the alternative for integration tests.
All three selected functions now have same-file test modules.
The blocking-operation modules are also gated off on wasm, where those methods are unavailable.

| Repository area | Existing tests and source inspected | Outcome for target selection |
| --- | --- | --- |
| Rust storage and indexing | Inline chunk/batcher tests, chunk and optimizer integration suites, and manifest tests in `re_log_encoding/tests/integration/footers_and_manifests.rs`. | Manifest merging already has direct assertions. In-memory providers are exercised by optimizer tests; neither is counted as untested. |
| Rust SDK and ingestion | Inline `recording_stream.rs` tests, gRPC-client write tests, importer integration tests, and log-channel source. | Selected three specific native channel gaps below; SDK flushing and channel flushing were not conflated. |
| Rust Viewer and blueprints | Shared Viewer integration suite and separate source test modules, including `test_view_class`; the earlier duplication branch also has `duplicate_tests.rs`. | Checked these locations rather than assuming no same-file test means no tests. No edits to the earlier duplication work. |
| Rust utilities and code generation | Quota-channel inline tests, backoff tests/doctests, and builder attribute/definition tests. | Existing assertions and generated output were not counted as new gaps. |
| C++ SDK | Catch2 suite and recursive CMake discovery; recording-stream, entity-path, and time-column code. | FFI and Arrow boundaries are possible future targets, but no zero-indirect-coverage claim is made. |
| Python SDK and notebook | SDK unit/integration/e2e suites, notebook tests, and interactive programs in `tests/python`. | Earlier 34 Python assignment cases are retained as additional work. |
| JavaScript/TypeScript and browser | Web Viewer and React wrappers, package scripts, and the shared Rust browser integration harness. | Missing TypeScript test filenames alone do not establish that the browser viewer is untested. |

The [full audit](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/Part2-Codebase-Audit.md) records concrete paths, search commands, rejected candidates, testability findings, and limitations.
The final targets share one crate because they form an important delivery boundary, not because the search was restricted to that crate.
The assignment permits functions as targets and does not require three languages or three crates.

### Existing method 1 LogSender flush acknowledgment

[`LogSender::flush_blocking`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/sender.rs#L86) sends a flush marker and waits for the receiving side to acknowledge it.
The SDK's gRPC-server sink relies on this delivery boundary.

- **Normal:** previously queued recording data is received before the flush marker, the callback acknowledges completion, and flush succeeds.
- **Boundary:** a zero timeout without an acknowledgment returns `FlushError::Timeout` but still queues the marker.
- **Failure:** a missing receiver returns `FlushError::Closed`; discarding the callback without acknowledgment also returns Closed.

The [four same-file tests](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/sender.rs#L156) use real channels and a scoped consumer thread.
They do not sleep; bounded waits prevent a regression from hanging the test indefinitely.

### Existing method 2 LogReceiver timeout and connection state

[`LogReceiver::recv_timeout`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver.rs#L78) distinguishes a quiet source from a disconnected one.
That distinction matters because a timeout must not make the Viewer discard a live stream.

- **Normal:** a queued message preserves its source and recording identifier.
- **Boundary:** zero-timeout polling with a live sender returns Timeout and keeps the connection active.
- **Failure:** after sender disconnection, the receive operation returns Disconnected and updates connection state.
- **Queue-drain boundary:** messages queued before sender shutdown remain readable; disconnection is observed after the queue drains.

The [four same-file tests](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver.rs#L124) check both results and connection-state transitions.
The existing receiver-set test exercises a different `recv_timeout` implementation on the set, not this receiver method.

### Existing method 3 LogReceiverSet source removal

[`LogReceiverSet::remove_by_uri`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver_set.rs#L60) disconnects matching network sources while preserving other ingestion.

- **Normal:** matching HTTP, proxy, and dataset sources are disconnected while an unrelated SDK source remains usable.
- **Boundary:** empty sets, empty input, duplicate matches, and local/JavaScript names that resemble a URI preserve existing behavior.
- **Failed-match path:** unknown or malformed URI text and differing query strings remove nothing. The method does not parse input or return an error.
- **Observable disconnection:** removed sources are checked from the sender side with `TrySendError::Disconnected`, rather than only counting entries.

The [four same-file tests](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver_set.rs#L218) characterize exact matching without adding normalization or validation features.

### Validation and relation to the earlier Python work

The crate already had three URL-display tests and one receiver-set test.
The selected functions lacked dedicated behavioral assertions; the claim is not that the entire crate was untested or that these functions could never execute indirectly.
No production behavior, dependencies, or public test seams were changed.

| Complete Rust crate suite | Passed | Skipped |
| --- | ---: | ---: |
| Before the added characterization | 4 | 0 |
| After the added characterization | 16 | 0 |

Evidence: [baseline output](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/part2-rust-before-tests.txt), [final output](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/part2-rust-after-tests.txt), and [Clippy output](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/part2-rust-clippy.txt).
The suite ran through `cargo nextest run --all-features --no-fail-fast -p re_log_channel`; formatting and Clippy with all targets/features pass.

The earlier Python characterization and completed startup cycle remain additional historical work; the revised Part 3 selects upstream issue #9211 and is still pending implementation.
Those 34 cases are separate from the 12 new Rust cases.
The Python coverage percentages in Parts 1 and 4 do not measure Rust and have not been relabeled as whole-project coverage.

Original commit: [A7-Tests `7989b769a5`](https://github.com/donnyboy72/rerun/commit/7989b769a5).
Revised Part 2 commit: [A7-Tests `d6501c09c5`](https://github.com/donnyboy72/rerun/commit/d6501c09c549e6df8da7a35c29499741e6a2c832).

## Part 3 Red Green Refactor on a real defect

### Selected upstream issue

[Issue #9211: Scale transform on 2D view does not affect label position](https://github.com/rerun-io/rerun/issues/9211) is the selected defect for the revised Part 3.
At the issue review it was open, unassigned, and labeled as a bug and Quick Issue.
The report includes reproduction code and describes labels that stay in the wrong place when the boxes they label are scaled between 2D spaces.
A maintainer acknowledged the issue while noting that using 3D transforms in 2D spaces has limitations.

| Item | Issue #9211 |
| --- | --- |
| Affected component | Native Rust spatial Viewer, `Boxes2D` visualization. |
| Trigger | Log boxes under a scaled child entity, then display them from the parent 2D space. |
| Reported behavior | Box geometry is scaled correctly, but labels remain at object-space positions. |
| Expected behavior | Label positions follow the same transform as the boxes. |
| Local investigation | Source inspection found geometry using `world_from_obj`, while label targets are built from object-space coordinates and passed through an identity conversion. |
| Reproduction status | Source-level candidate confirmed; no failing automated test or local visual reproduction is claimed yet. |
| Implementation status | Pending: no #9211 fix, Red commit, Green commit, or Refactor commit exists yet. |

Affected source in this fork: [`boxes2d.rs`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/views/re_view_spatial/src/visualizers/boxes2d.rs#L55).
The [current upstream file](https://github.com/rerun-io/rerun/blob/main/crates/views/re_view_spatial/src/visualizers/boxes2d.rs) was also checked during issue selection and showed the same coordinate-space mismatch.
This is evidence for choosing the candidate, not a substitute for the genuinely failing test required by the assignment.

### Red plan and required evidence

Reproduce a scaled `Boxes2D` label placement and assert that its target follows the geometry's transform.
Check both a per-box label and the single shared-label path, since the visualizer constructs those targets separately.
Use a same-file `#[cfg(test)] mod tests` block where practical, following the maintainer's placement guidance.
If a production seam is required to reach label generation without a full renderer, document the exact change and preserve current behavior before fixing it.
Capture a failure caused by wrong coordinates, then commit that failing regression test.
**Status: pending; no Red output is available for #9211.**

### Green plan and required evidence

Apply the smallest change that puts the label targets in the same coordinate space as the transformed boxes.
Preserve existing label-selection policy and verify that identity transforms keep their existing behavior.
Run the full affected test suite and record its actual output, including any environment failures.
**Status: pending; no passing regression or Green commit is claimed for #9211.**

### Refactor plan and required evidence

After Green, simplify any repeated coordinate conversion if that improves the structure.
Keep the regression tests unchanged; explain if no further refactoring is warranted.
**Status: pending; no Refactor commit exists for #9211.**

### Earlier completed cycle retained as additional work

The following commits fix the separate invalid-`RERUN_STRICT` startup defect.
They remain valid historical evidence, but they do not reproduce or fix upstream issue #9211 and must not be presented as its completed cycle.

#### Earlier defect and reproduction

Reading the configuration code exposed an initialization-order error.
With `RERUN_STRICT=invalid`, importing `rerun` printed a diagnostic and then raised `NameError` because `_strict_mode` had not been assigned yet.
Calling the parser after importing the SDK would miss this defect because the fallback already exists.

#### Earlier Red

Three [fresh-process regression cases](https://github.com/donnyboy72/rerun/blob/cb7c42c742/rerun_py/tests/unit/test_strict_mode_environment.py#L41) reproduce startup with an invalid word, an empty value, and a whitespace-padded value.
They assert successful import, the diagnostic, and the resulting false strict mode.
All three genuinely failed before the fix with the expected `NameError`.

Commit: [A7-Red `cb7c42c742`](https://github.com/donnyboy72/rerun/commit/cb7c42c742).
Evidence: [captured failure output](https://github.com/donnyboy72/rerun/blob/cb7c42c742/docs/assignment-12/red-tests.txt).

#### Earlier Green

The smallest fix initializes `_strict_mode = False` before environment parsing.
Valid settings still select their existing modes; invalid settings retain the existing diagnostic and preserve the current mode on subsequent calls.
All 34 new cases pass, and the complete Python unit suite reports **1,031 passed, 4 skipped**.
The broader suite was also run; its limitations are recorded in Testing Evolution below.

Commit: [A7-Green `94d2888f6e`](https://github.com/donnyboy72/rerun/commit/94d2888f6e).
Evidence: [Green unit-suite output](https://github.com/donnyboy72/rerun/blob/94d2888f6e/docs/assignment-12/green-unit-tests.txt).

#### Earlier Refactor

The parser now uses early returns instead of nested conditionals, and a comment explains why the fallback must exist before parsing.
The tests remain unchanged from the Red commit.
Ruff lint and formatting checks, `pixi run rs-fmt`, and `git diff --check` passed.
The final full unit-suite result remains **1,031 passed, 4 skipped**.

Commit: [A7-Refactor `9b6e787973`](https://github.com/donnyboy72/rerun/commit/9b6e787973cb52af20bc3272aa1fdfed07e37753).
Evidence: [final unit-suite output](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/refactor-unit-tests.txt).

## Part 4 What the code told us

### Testability findings and design principles

The revised native targets expose these design concerns:

| Rust function | Testability obstacle | Principle and possible improvement |
| --- | --- | --- |
| `LogSender::flush_blocking` | Progress depends on a receiver-owned callback and a timeout. | Low Coupling and Protected Variations: explicit acknowledgment and scoped threads isolate scheduling; a clock/scheduler seam could help if elapsed-time policy expands. |
| `LogReceiver::recv_timeout` | Connection state changes lazily when a receive operation detects disconnection. | Information Expert: verify the transition with channel lifetime rather than treating the atomic flag as an independent state owner. |
| `LogReceiverSet::remove_by_uri` | Matching branches on concrete source variants and their display strings. | High Cohesion and Protected Variations: a source-owned matching operation could localize future matching policies. |

The original Python defect and additional tests also revealed the following obstacles:

| Component | Obstacle encountered | Design principle | Proposed improvement |
| --- | --- | --- | --- |
| `LoggingHandler.emit` | Imports the outgoing logging destination internally, tying conversion to recording machinery. | Low Coupling and Protected Variations. | Inject a log callable so the destination is an explicit boundary. |
| `script_setup` | Initializes global state and can start network, filesystem, and GUI operations. | Low Coupling and High Cohesion. | Separate sink-selection policy from effects, or inject a recording factory. |
| `default_strict_mode` | Reads the environment and module state during import, making behavior depend on initialization order. | Information Expert and Protected Variations. | Give a pure value parser an explicit fallback and keep environment access at the boundary. |

Only the earlier Python startup fix and its behavior-preserving refactor were implemented; the newly selected #9211 fix remains pending.
The larger design changes above remain proposals.

### Testing Evolution

| Python SDK metric | Matched before | After |
| --- | ---: | ---: |
| Line coverage | 74.54% | 74.74% |
| Branch coverage | 50.25% | 50.82% |
| coverage.py combined | 70.97% | 71.22% |
| Passing tests | 1,549 | 1,583 |
| Failing tests | 2 | 2 |
| Skipped tests | 16 | 16 |

Reports: [before coverage](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/matched-before-coverage.txt), [after coverage](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/matched-after-coverage.txt), [baseline test output](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/matched-before-tests.txt), and [final test output](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/matched-after-tests.txt).

Both failures are the headless Viewer lifecycle cases `test_viewer_dies_on_client_close` and `test_viewer_can_restart_on_same_port`.
The executable panics loading `Global.Typography.Body`, and process teardown reports permission errors.
Both reproduce without the assignment changes.
The full Python unit suite is green, but the broader suite is not fully green and no passing CI result is claimed.
The small coverage increase is consistent with adding focused tests to a large SDK; its size is not the measure of assertion quality.
The later Part 2 revision adds 12 Rust tests with a separate complete-crate result of **16 passed, 0 skipped**.
These tests do not change the denominator of the earlier Python reports, and no Rust or entire-project coverage percentage is claimed.

### Whether the defect is worth reporting upstream

The selected defect is already reported in [upstream issue #9211](https://github.com/rerun-io/rerun/issues/9211), so a duplicate issue is unnecessary.
A verified reproduction and regression test could add useful evidence once the issue is reproduced locally.
The existing Python startup fix concerns a different defect.
No issue comment, new issue, or upstream PR has been posted.

## Part 5 Write-up

### What testing revealed about the architecture

The native channel boundary separates sending, receiving, acknowledgment, and source selection, but correctness depends on their shared lifetime and state transitions.
The Python SDK also separates Arrow conversion from recording and Viewer operations, while short boundary functions still hide global state and external effects.
Testing them required isolating those effects while preserving real parsing and data conversion.

### Defect discovery and smallest fix

The revised Part 3 uses an existing upstream report of labels that fail to follow scaled 2D boxes.
Source inspection identified a likely geometry/label coordinate-space mismatch, but a failing regression and smallest verified fix are still pending.
Part 3 separately preserves the earlier Python startup fix and its genuine Red/Green/Refactor evidence.

### Where AI helped and where it misled

Codex helped identify initialization order as the reason fresh-process tests were necessary and preserved distinct failing and passing commits.
It initially assumed that no directly named test meant `build_column_args` was untested.
Coverage showed existing indirect exercise, so that target was replaced rather than counted toward the three.
It also initially invoked tests under socket restrictions and with an older system Viewer, creating misleading environment failures.
Those runs were preserved and distinguished from the matched comparison.
It also initially restricted target selection to Python; the student corrected that scope, leading to the codebase-wide audit and the three native functions now used in Part 2.
The student's personal assessment of AI use still needs review.

### Component least comfortable to change without tests

`LogSender::flush_blocking` is the component least comfortable to change without tests because returning before acknowledgment can falsely report that earlier recording data was delivered.
The characterization checks data-before-marker ordering and distinguishes timeout from a closed channel; it does not claim to verify every downstream transport.
This judgment should be reviewed by the student before submission.

## Part 6 In-class presentation walkthrough

Two minutes, no slides, using GitHub and this wiki.
The revised #9211 demo is not ready until its Red/Green/Refactor evidence exists; the table below describes the intended walkthrough.

| Time | What to show | What to explain |
| --- | --- | --- |
| 0:00–0:35 | Issue #9211 and its future Red commit/output. | Scaled boxes and their labels must use the same coordinate space. Evidence pending. |
| 0:35–1:00 | Future #9211 Green commit and affected-suite output. | Show the smallest verified label-transform fix. Evidence pending. |
| 1:00–1:25 | Part 2 receiver timeout test in its same-file Rust test module. | A quiet live sender must remain connected; sender disconnection is a different result and state transition. |
| 1:25–1:45 | Future #9211 Refactor commit or rationale. | Explain the structural improvement with regression tests unchanged. Evidence pending. |
| 1:45–2:00 | Testing Evolution and AI assessment. | The assistant confused missing direct tests with missing coverage; coverage alone does not prove assertions. |

The full [demo notes](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/Demo.md) provide additional speaking guidance.
The linked demo notes and original commit links describe the earlier cycle.
Replace them with the revised #9211 evidence before presenting that issue as the submitted Part 3.

## Submission checklist

- [x] Repository-wide test-location and candidate audit across native Rust, C++, Python/notebook, and JavaScript/browser code.
- [x] Three native Rust functions characterized with 12 normal, boundary, and failure cases in same-file test modules.
- [x] Complete affected Rust crate suite passes: 16 tests, 0 skipped.
- [x] Original A7-Tests and supplemental native-characterization commit published in this fork.
- [x] Earlier Python startup cycle preserved with failing Red output and passing Green/Refactor checks.
- [x] Upstream issue #9211 selected and affected local/upstream source inspected.
- [ ] Reproduce #9211 with a genuinely failing test and capture its Red output.
- [ ] Implement the smallest #9211 fix and record the full affected-suite result.
- [ ] Refactor with the #9211 tests unchanged, or explain why further refactoring is unwarranted.
- [ ] Update coverage and final submission/demo links for the revised Part 3.
- [x] Before and after coverage reports committed under `docs/`.
- [x] Testability findings connected to design principles and proposed improvements.
- [x] Testing Evolution records the scope, results, and remaining integration failures.
- [x] Wiki page and AI Use Log published.
- [ ] Student review of the code, personal AI assessment, and component-risk judgment.
- [ ] Resolve the two existing Viewer lifecycle failures in a working environment before claiming a fully passing broader suite.
- [ ] Rehearse and give the two-minute in-class demo.
- [ ] Submit the four commit links and this wiki link on OAKS.

## AI Use Log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-11-11 | OpenAI Codex | Read Assignment 12 and repository instructions; created the assignment branch; inspected coverage gaps; authored characterization and regression tests; fixed the startup defect; refactored the parser; prepared the write-up and demo notes. | Preserved three genuine Red failures; passed all 34 new cases and the complete unit suite; measured matched before and after coverage; reproduced both broader-suite Viewer failures in the baseline; checked Python lint, formatting, and unchanged regression tests. Student review remains pending. |
| This follow-up | OpenAI Codex | Published the four commits to the student's fork and published the wiki, then reorganized this page to match the existing assignment pages with numbered parts, evidence, presentation guidance, checklist, and an embedded AI Use Log. | Compared Security Analysis, Design Patterns, and Logical Architecture structures; checked commit identifiers, source anchors, and saved results. This update changes wiki documentation only and does not claim a new test run. No upstream PR or issue was opened. |
| Test-location review | OpenAI Codex | Rechecked Part 2 after the student supplied maintainer guidance about inline Rust tests and crate integration tests. Added a baseline audit distinguishing missing behavioral assertions from existing imports, interactive callers, and related tests. | Inspected the original Python modules and baseline test references, existing exception tests, interactive startup callers, and the earlier Rust duplication source and separate test module. Kept the Python tests in the established pytest directory; no implementation changes or new test run. |
| Codebase-wide revision | OpenAI Codex | Expanded Part 2 beyond Python after student correction; reviewed test locations across Rerun, rejected already exercised candidates, and added three native Rust characterization targets while retaining the original Python work. | Original native crate suite: 4 passed. Final suite: 16 passed, including 12 new cases. All-feature/all-target Clippy, Rust formatting, and diff checks pass. Production behavior and dependencies are unchanged. The static audit is not whole-project coverage. |
| Upstream issue selection | OpenAI Codex | Searched upstream bug reports and selected #9211 for the revised Part 3, then updated the issue description, planned cycle, checklist, and demo status. | Read the public issue and discussion, checked open/unassigned status, and compared the local and current upstream box visualizer. Source inspection only: no #9211 reproduction, regression test, fix, or new test run is claimed. No upstream interaction. |
| Pre-existing test recheck | OpenAI Codex | Clarified Part 2 as three existing methods and added a baseline evidence table after a request to check `.test` files and tests embedded in source. | Inspected the original sender, receiver, and receiver-set source, all four original crate tests, separate test locations, and exact method references. Distinguished the tested receiver-set class from its untested URI-removal method and distinguished two different receive-timeout methods. No code changes or new test run. |

The [detailed AI Use Log](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/AI-Use-Log.md) preserves the assistant's initial mistakes and the remaining student review responsibilities.
