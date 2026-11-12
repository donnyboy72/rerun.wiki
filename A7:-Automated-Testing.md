# A7: Automated Testing

This assignment characterizes Rerun's native ingestion channels and applies Red, Green, Refactor to a real Python SDK startup defect.
The three primary Part 2 targets were selected after reviewing test locations across the Rust, C++, Python/notebook, and JavaScript/browser codebase.
No new features were added.

**Status:** the original four assignment commits and a supplemental A7-Tests commit are published in this fork's `main`, and the complete Python unit suite passes with **1,031 passed and 4 skipped**.
The broader Python SDK suite has **1,583 passed, 2 failed, and 16 skipped**; the same two headless Viewer failures reproduce in the matched baseline.
The complete affected Rust channel suite passes **16 tests**, including 12 new characterization cases.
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

### Component 1 LogSender flush acknowledgment

[`LogSender::flush_blocking`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/sender.rs#L86) sends a flush marker and waits for the receiving side to acknowledge it.
The SDK's gRPC-server sink relies on this delivery boundary.

- **Normal:** previously queued recording data is received before the flush marker, the callback acknowledges completion, and flush succeeds.
- **Boundary:** a zero timeout without an acknowledgment returns `FlushError::Timeout` but still queues the marker.
- **Failure:** a missing receiver returns `FlushError::Closed`; discarding the callback without acknowledgment also returns Closed.

The [four same-file tests](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/sender.rs#L156) use real channels and a scoped consumer thread.
They do not sleep; bounded waits prevent a regression from hanging the test indefinitely.

### Component 2 LogReceiver timeout and connection state

[`LogReceiver::recv_timeout`](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver.rs#L78) distinguishes a quiet source from a disconnected one.
That distinction matters because a timeout must not make the Viewer discard a live stream.

- **Normal:** a queued message preserves its source and recording identifier.
- **Boundary:** zero-timeout polling with a live sender returns Timeout and keeps the connection active.
- **Failure:** after sender disconnection, the receive operation returns Disconnected and updates connection state.
- **Queue-drain boundary:** messages queued before sender shutdown remain readable; disconnection is observed after the queue drains.

The [four same-file tests](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/crates/store/re_log_channel/src/receiver.rs#L124) check both results and connection-state transitions.
The existing receiver-set test exercises a different `recv_timeout` implementation on the set, not this receiver method.

### Component 3 LogReceiverSet source removal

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

The earlier Python characterization remains additional work, and the Python startup defect still supplies Part 3's Red/Green/Refactor sequence.
Those 34 cases are separate from the 12 new Rust cases.
The Python coverage percentages in Parts 1 and 4 do not measure Rust and have not been relabeled as whole-project coverage.

Original commit: [A7-Tests `7989b769a5`](https://github.com/donnyboy72/rerun/commit/7989b769a5).
Revised Part 2 commit: [A7-Tests `d6501c09c5`](https://github.com/donnyboy72/rerun/commit/d6501c09c549e6df8da7a35c29499741e6a2c832).

## Part 3 Red Green Refactor on a real defect

### Defect and reproduction

Reading the configuration code exposed an initialization-order error.
With `RERUN_STRICT=invalid`, importing `rerun` printed a diagnostic and then raised `NameError` because `_strict_mode` had not been assigned yet.
Calling the parser after importing the SDK would miss this defect because the fallback already exists.

### Red

Three [fresh-process regression cases](https://github.com/donnyboy72/rerun/blob/cb7c42c742/rerun_py/tests/unit/test_strict_mode_environment.py#L41) reproduce startup with an invalid word, an empty value, and a whitespace-padded value.
They assert successful import, the diagnostic, and the resulting false strict mode.
All three genuinely failed before the fix with the expected `NameError`.

Commit: [A7-Red `cb7c42c742`](https://github.com/donnyboy72/rerun/commit/cb7c42c742).
Evidence: [captured failure output](https://github.com/donnyboy72/rerun/blob/cb7c42c742/docs/assignment-12/red-tests.txt).

### Green

The smallest fix initializes `_strict_mode = False` before environment parsing.
Valid settings still select their existing modes; invalid settings retain the existing diagnostic and preserve the current mode on subsequent calls.
All 34 new cases pass, and the complete Python unit suite reports **1,031 passed, 4 skipped**.
The broader suite was also run; its limitations are recorded in Testing Evolution below.

Commit: [A7-Green `94d2888f6e`](https://github.com/donnyboy72/rerun/commit/94d2888f6e).
Evidence: [Green unit-suite output](https://github.com/donnyboy72/rerun/blob/94d2888f6e/docs/assignment-12/green-unit-tests.txt).

### Refactor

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

Only the defect fix and behavior-preserving refactor were implemented.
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

The startup defect is worth reporting because a configuration typo prevents the entire SDK from importing.
It has a small reproducible case and a minimal fix.
No upstream issue or PR has been opened; the implementation is published only in this fork.

## Part 5 Write-up

### What testing revealed about the architecture

The native channel boundary separates sending, receiving, acknowledgment, and source selection, but correctness depends on their shared lifetime and state transitions.
The Python SDK also separates Arrow conversion from recording and Viewer operations, while short boundary functions still hide global state and external effects.
Testing them required isolating those effects while preserving real parsing and data conversion.

### Defect discovery and smallest fix

The invalid-environment fallback referred to a value that did not exist during import.
A fresh interpreter exposed the problem; initializing the fallback before parsing fixed it without changing valid configuration behavior.
Part 3 links the failing test, smallest fix, and unchanged-test refactor.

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

| Time | What to show | What to explain |
| --- | --- | --- |
| 0:00–0:35 | Part 3 Red commit and captured failure output. | A fresh process reveals an undefined fallback that an imported-state test misses. |
| 0:35–1:00 | Green commit and passing unit-suite output. | One initialization line fixes startup and preserves existing valid-value behavior. |
| 1:00–1:25 | Part 2 receiver timeout test in its same-file Rust test module. | A quiet live sender must remain connected; sender disconnection is a different result and state transition. |
| 1:25–1:45 | Refactor commit. | Early returns simplify the parser while tests remain unchanged. |
| 1:45–2:00 | Testing Evolution and AI assessment. | The assistant confused missing direct tests with missing coverage; coverage alone does not prove assertions. |

The full [demo notes](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/Demo.md) provide additional speaking guidance.
Use the actual commit links in this page for the four submission links.

## Submission checklist

- [x] Repository-wide test-location and candidate audit across native Rust, C++, Python/notebook, and JavaScript/browser code.
- [x] Three native Rust functions characterized with 12 normal, boundary, and failure cases in same-file test modules.
- [x] Complete affected Rust crate suite passes: 16 tests, 0 skipped.
- [x] Original A7-Tests and supplemental native-characterization commit published in this fork.
- [x] A7-Red commit contains genuinely failing regression tests and captured failure output.
- [x] A7-Green commit applies the smallest fix; the full Python unit suite passes.
- [x] A7-Refactor improves structure with tests unchanged and still passing.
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

The [detailed AI Use Log](https://github.com/donnyboy72/rerun/blob/d6501c09c549e6df8da7a35c29499741e6a2c832/docs/assignment-12/AI-Use-Log.md) preserves the assistant's initial mistakes and the remaining student review responsibilities.
