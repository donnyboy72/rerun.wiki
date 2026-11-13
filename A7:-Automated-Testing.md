# A7: Automated Testing

This assignment characterizes three existing native Rust log-channel methods and fixes a real defect in one of them, `LogSender::flush_blocking`.
Part 3 now follows directly from Part 2: extending characterization to a wake-driven receiver revealed that flush waited for acknowledgment before waking the receiver.
No new features were added.

**Status:** the matching native A7-Tests, A7-Red, A7-Green, and A7-Refactor commits are published in this fork's `main`.
The genuine Red failure is captured; Green and Refactor each pass the **complete affected crate suite: 17 passed, 0 skipped**.
The tests are unchanged from Red through Refactor.
The earlier Python cycle and upstream #9211 research remain historical work and are not presented as this native fix.
No upstream issue, comment, or PR was posted.

## Scope and evidence

The code baseline is [`151102da35`](https://github.com/donnyboy72/rerun/tree/151102da35b14cd3c4c46040c27478c438229aa9).
Part 2 characterization is [`d6501c09c5`](https://github.com/donnyboy72/rerun/tree/d6501c09c549e6df8da7a35c29499741e6a2c832); the final native cycle ends at [`c94f4fbaeb`](https://github.com/donnyboy72/rerun/tree/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5).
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

The earlier Python characterization and startup cycle remain additional historical work; Part 3 now fixes a native flush defect in the first method selected here.
Those 34 cases are separate from the 12 new Rust cases.
The Python coverage percentages in Parts 1 and 4 do not measure Rust and have not been relabeled as whole-project coverage.

Original commit: [A7-Tests `7989b769a5`](https://github.com/donnyboy72/rerun/commit/7989b769a5).
Revised Part 2 commit: [A7-Tests `d6501c09c5`](https://github.com/donnyboy72/rerun/commit/d6501c09c549e6df8da7a35c29499741e6a2c832).

## Part 3 Red Green Refactor on a real defect

### What the objects and messages mean

The sender and receiver in these diagrams are program objects, not people.
They represent the two sides of Rerun's internal data channel.

| Object or message | What it is | Plain-language meaning |
| --- | --- | --- |
| Sender | Rerun's `LogSender`, which queues messages and provides `flush_blocking`. | The code handing recording data to another part of Rerun. |
| Queue | The internal channel holding messages until the receiver reads them. | A waiting line for data; putting an item here does not itself run the receiver. |
| Receiver | Rerun's `LogReceiver`, used by code that reads and handles queued messages. | The receiving side that needs to check the waiting line. In this reproduction, it waits for notification before checking. |
| Flush marker | A `SmartMessagePayload::Flush` message queued after earlier data. | A request to finish handling the earlier messages and then reply. |
| Wake notification | The callback registered through `LogReceiver::set_waker`. | A bell telling the receiving code there is work to do. It does not carry the recording data. |
| Acknowledgment | The receiver invokes the marker's `on_flush_done` callback. | The reply that allows `flush_blocking` to finish successfully. It is not a guarantee of permanent disk storage. |
| Timeout | The acknowledgment does not arrive within the supplied time limit. | The sender stops waiting and returns `FlushError::Timeout`. |

### Before the fix the receiver is not awakened

```mermaid
sequenceDiagram
    participant S as Sender
    participant Q as Queue
    participant R as Receiver

    Note over R: Waiting for a wake notification
    S->>Q: Add flush marker after earlier data
    Note over S: Wait for acknowledgment
    Note over Q: Flush marker sits unread
    Note over R: Still waiting for notification
    Note over S,R: Neither side can make progress
    Note over S: Timeout returns an error
```

The broken order is **queue the marker → wait for a reply → wake the receiver**.
The receiving code needs the notification before it can read and acknowledge the marker, but the sender waits for that acknowledgment first.
With a finite timeout, the function returns an error before reaching its wake call.

### After the fix wake the receiver before waiting

```mermaid
sequenceDiagram
    participant S as Sender
    participant Q as Queue
    participant R as Receiver

    Note over R: Waiting for a wake notification
    S->>Q: Add flush marker after earlier data
    S->>R: Wake up there is something to read
    Note over S: Wait for acknowledgment
    R->>Q: Read earlier data then the flush marker
    R-->>S: Acknowledgment done
    Note over S: Flush returns successfully
```

The corrected order is **queue the marker → wake the receiver → wait for a reply**.
The receiver can now read the queue and acknowledge the flush marker while the sender waits.
The Green fix moves the existing notification before the acknowledgment wait.

These diagrams show the wake-driven condition reproduced by the regression test, not every Rerun receiver's execution model.
The old code can still succeed if the receiver is already polling or another event wakes it.
No particular normal Viewer workflow is claimed to trigger this consistently.

### Defect found by extending Part 2 characterization

The selected defect is in `LogSender::flush_blocking`, the first method characterized in Part 2.
Its original happy-path test used a receiver that polled independently of wake notifications.
That left a missing case: a receiver that polls only after the callback registered with `LogReceiver::set_waker` runs.

The implementation queued a flush marker, waited for the receiver to acknowledge it, and only then called the receiver's waker.
A wake-driven receiver cannot process the marker before that notification, so flush can time out even though the receiver is alive.
With an effectively unlimited timeout, the wait can continue indefinitely.
The shared channel documents that a sender should wake the receiver whenever it sends a message.

A targeted upstream search for open issues containing `flush` and `waker` found no match during investigation; this is not a guarantee that no related report exists.
The cycle uses the assignment's second option: a defect exposed by extending characterization of existing code.
Previously researched issue #9211 concerns unrelated 2D labels and was not reproduced or fixed here.

### Red write a genuinely failing regression and commit it failing

The same-file test is `flush_when_receiver_waits_for_wake_notifies_before_waiting_for_ack` in `sender.rs`.
It installs a real wake callback, uses a bounded notification channel, and starts a scoped consumer that does not poll the data channel until notified.
When notified, the consumer receives the actual flush marker and calls its acknowledgment callback.
The receiver remains alive throughout, so the failure cannot be explained by a disconnected receiver.
There are no sleeps; bounded waits prevent an indefinite hang.

Command:

```sh
PATH="$PWD/.pixi/envs/default/bin:$PATH" cargo nextest run --all-features --no-fail-fast -p re_log_channel flush_when_receiver_waits_for_wake
```

The unchanged production code produced this captured failure:

```text
flush must wake its receiver before awaiting acknowledgment; got Err(Timeout), receiver woke: false
Summary: 1 test run: 0 passed, 1 failed, 16 skipped
```

The other sixteen tests were filtered out for this targeted Red run.
The test therefore fails for the ordering defect, rather than passing before any fix.

Commit: [A7-Red `e91844fba1`](https://github.com/donnyboy72/rerun/commit/e91844fba1).
Evidence: [Red failure output](https://github.com/donnyboy72/rerun/blob/e91844fba1/docs/assignment-12/part3-native-red-tests.txt).

### Green make the least change and run the whole affected suite

The smallest fix moves the existing wake block immediately after queuing the marker and before waiting for acknowledgment.
No new API, dependency, thread, or acknowledgment mechanism was added.
The regression and Part 2 tests were unchanged.

| Before | After |
| --- | --- |
| Queue flush marker → wait for acknowledgment → wake receiver. | Queue flush marker → wake receiver → wait for acknowledgment. |

Command:

```sh
PATH="$PWD/.pixi/envs/default/bin:$PATH" cargo nextest run --all-features --no-fail-fast -p re_log_channel
```

Actual complete affected-crate result:

```text
Summary: 17 tests run: 17 passed, 0 skipped
```

This runs all tests in `re_log_channel`, including the twelve Part 2 characterization cases and the new regression, rather than just the failing test.
It is not a claim that the entire multi-language workspace or every downstream integration was rerun.

Commit: [A7-Green `ea5ae0246b`](https://github.com/donnyboy72/rerun/commit/ea5ae0246b).
Evidence: [Green full affected-suite output](https://github.com/donnyboy72/rerun/blob/ea5ae0246b/docs/assignment-12/part3-native-green-tests.txt).

### Refactor improve the structure with tests unchanged

Four identical wake blocks were consolidated into a private `wake_receiver` helper used by send, try-send, flush, and quit.
The helper retains Green's locking and callback behavior.
Flush keeps its corrected wake-before-wait order, with a comment explaining why that order matters.

The full affected suite was rerun and again reported **17 passed, 0 skipped**.
Clippy with all features and targets and warnings denied, repository Rust formatting, and diff checks pass.
The entire sender test module was compared byte-for-byte to Red and is identical; no other test source changed during Green or Refactor.

Commit: [A7-Refactor `c94f4fbaeb`](https://github.com/donnyboy72/rerun/commit/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5).
Evidence: [Refactor full affected-suite output](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/part3-native-refactor-tests.txt), [unchanged-test verification](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/part3-native-unchanged-tests.json), and [Clippy output](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/part3-native-clippy.txt).

### Four current submission commits

| Required commit | Link |
| --- | --- |
| A7-Tests characterize the three native methods | [`d6501c09c5`](https://github.com/donnyboy72/rerun/commit/d6501c09c5) |
| A7-Red commit the genuine flush failure | [`e91844fba1`](https://github.com/donnyboy72/rerun/commit/e91844fba1) |
| A7-Green move the wake before the wait | [`ea5ae0246b`](https://github.com/donnyboy72/rerun/commit/ea5ae0246b) |
| A7-Refactor consolidate receiver notification | [`c94f4fbaeb`](https://github.com/donnyboy72/rerun/commit/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5) |

The [full native cycle notes](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/Part3-Native-Flush.md) include the reproduction design and limitations.
The earlier Python cycle is retained in Git history, but its commits and test output are not evidence for this defect.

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

The native flush ordering fix and private wake-helper refactor are implemented.
The earlier Python startup fix remains additional history; broader clock/scheduler and URI-policy changes remain proposals.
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
The native crate progressed from **4 passing tests** at baseline to **16** after Part 2 characterization and **17** after the Part 3 regression and fix.
Both native Green and Refactor runs pass the complete affected-crate suite with no skips.
These tests do not change the denominator of the earlier Python reports, and no Rust or entire-project coverage percentage is claimed.

### Whether the defect is worth reporting upstream

The native flush defect is worth reporting because notification order can make a live receiver appear to time out, and the reproduction and fix are small.
A targeted search found no matching open flush/waker report, but a full duplicate check would still be needed before reporting.
Issue #9211 is unrelated and is not used to claim that this defect is already reported.
No upstream comment, issue, or PR was posted.

## Part 5 Write-up

### What testing revealed about the architecture

The native channel boundary separates sending, receiving, acknowledgment, and source selection, but correctness depends on their shared lifetime and state transitions.
The Python SDK also separates Arrow conversion from recording and Viewer operations, while short boundary functions still hide global state and external effects.
Testing them required isolating those effects while preserving real parsing and data conversion.

### Defect discovery and smallest fix

Extending Part 2's flush characterization exposed a wake-driven receiver that could not acknowledge the marker until notified.
The new Red test genuinely failed with Timeout and no wake.
Green moves the existing wake before the wait; the private-helper Refactor keeps the tests unchanged.
Part 3 links the real failure, smallest fix, and passing complete affected-suite output.

### Where AI helped and where it misled

Codex helped identify initialization order as the reason fresh-process tests were necessary and preserved distinct failing and passing commits.
It initially assumed that no directly named test meant `build_column_args` was untested.
Coverage showed existing indirect exercise, so that target was replaced rather than counted toward the three.
It also initially invoked tests under socket restrictions and with an older system Viewer, creating misleading environment failures.
Those runs were preserved and distinguished from the matched comparison.
It also initially restricted target selection to Python; the student corrected that scope, leading to the codebase-wide audit and the three native functions now used in Part 2.
The native regression harness initially used an unbounded notification channel; Clippy prompted correction to a bounded channel before the final Red commit and failure capture.
The student's personal assessment of AI use still needs review.

### Component least comfortable to change without tests

`LogSender::flush_blocking` is the component least comfortable to change without tests because returning before acknowledgment can falsely report that earlier recording data was delivered.
The characterization checks data-before-marker ordering and distinguishes timeout from a closed channel; it does not claim to verify every downstream transport.
This judgment should be reviewed by the student before submission.

## Part 6 In-class presentation walkthrough

Two minutes, no slides, using GitHub and this wiki.
Use the four current native submission commits listed in Part 3.

| Time | What to show | What to explain |
| --- | --- | --- |
| 0:00–0:35 | Native Red commit and captured failure output. | The sender waits for acknowledgment before waking a receiver that depends on notification. |
| 0:35–1:00 | Native Green diff and 17-passing full affected-suite result. | The smallest fix moves the existing wake before the wait. |
| 1:00–1:25 | Part 2 receiver timeout test in its same-file Rust module. | A quiet live sender stays connected; sender disconnection is a different result and state transition. |
| 1:25–1:45 | Native Refactor and unchanged-test proof. | One private wake helper removes repetition while preserving Green behavior. |
| 1:45–2:00 | AI assessment and validation scope. | Explain the initial Python-only selection and bounded-channel correction; 17 tests covers the affected crate, not the whole workspace. |

The updated [demo notes](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/Demo.md) follow this native cycle.

## Submission checklist

- [x] Codebase-wide test-location and candidate audit, including inline and separate tests.
- [x] Three existing native methods characterized with twelve normal, boundary, and failure cases.
- [x] A7-Tests native characterization commit published in this fork.
- [x] A7-Red genuinely fails for the native flush defect, with captured output committed.
- [x] A7-Green makes the smallest fix and passes the complete affected-crate suite: 17 tests.
- [x] A7-Refactor improves structure; tests are unchanged and all seventeen pass.
- [x] Testability findings connect actual obstacles to design principles.
- [x] Earlier Python before/after coverage reports remain under `docs/`, with their limited scope stated.
- [x] Wiki, current four commit links, AI Use Log, and demo notes published.
- [ ] Student review of the implementation and personal AI assessment.
- [ ] Native before/after coverage percentages remain unmeasured; do not present the earlier Python percentages as Rust coverage.
- [ ] Rehearse and give the two-minute demo.
- [ ] Submit the four current native commit links and this wiki link on OAKS.

## AI Use Log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-11-11 | OpenAI Codex | Read Assignment 12 and repository instructions; created the assignment branch; inspected coverage gaps; authored characterization and regression tests; fixed the startup defect; refactored the parser; prepared the write-up and demo notes. | Preserved three genuine Red failures; passed all 34 new cases and the complete unit suite; measured matched before and after coverage; reproduced both broader-suite Viewer failures in the baseline; checked Python lint, formatting, and unchanged regression tests. Student review remains pending. |
| This follow-up | OpenAI Codex | Published the four commits to the student's fork and published the wiki, then reorganized this page to match the existing assignment pages with numbered parts, evidence, presentation guidance, checklist, and an embedded AI Use Log. | Compared Security Analysis, Design Patterns, and Logical Architecture structures; checked commit identifiers, source anchors, and saved results. This update changes wiki documentation only and does not claim a new test run. No upstream PR or issue was opened. |
| Test-location review | OpenAI Codex | Rechecked Part 2 after the student supplied maintainer guidance about inline Rust tests and crate integration tests. Added a baseline audit distinguishing missing behavioral assertions from existing imports, interactive callers, and related tests. | Inspected the original Python modules and baseline test references, existing exception tests, interactive startup callers, and the earlier Rust duplication source and separate test module. Kept the Python tests in the established pytest directory; no implementation changes or new test run. |
| Codebase-wide revision | OpenAI Codex | Expanded Part 2 beyond Python after student correction; reviewed test locations across Rerun, rejected already exercised candidates, and added three native Rust characterization targets while retaining the original Python work. | Original native crate suite: 4 passed. Final suite: 16 passed, including 12 new cases. All-feature/all-target Clippy, Rust formatting, and diff checks pass. Production behavior and dependencies are unchanged. The static audit is not whole-project coverage. |
| Upstream issue selection | OpenAI Codex | Searched upstream bug reports and selected #9211 for the revised Part 3, then updated the issue description, planned cycle, checklist, and demo status. | Read the public issue and discussion, checked open/unassigned status, and compared the local and current upstream box visualizer. Source inspection only: no #9211 reproduction, regression test, fix, or new test run is claimed. No upstream interaction. |
| Pre-existing test recheck | OpenAI Codex | Clarified Part 2 as three existing methods and added a baseline evidence table after a request to check `.test` files and tests embedded in source. | Inspected the original sender, receiver, and receiver-set source, all four original crate tests, separate test locations, and exact method references. Distinguished the tested receiver-set class from its untested URI-removal method and distinguished two different receive-timeout methods. No code changes or new test run. |
| 2026-11-12 native Part 3 | OpenAI Codex | Matched Part 3 to Part 2 by extending flush characterization; committed a genuine failure, moved notification before acknowledgment waiting, and extracted repeated wake logic. Updated the native submission links and demo. | Red: Err(Timeout), receiver woke false. Green and Refactor: complete affected crate 17 passed, 0 skipped. Tests match Red byte-for-byte; warnings-denied Clippy, Rust formatting, and diff checks pass. No entire-workspace or native coverage-percentage claim; no upstream posts. |

The [detailed AI Use Log](https://github.com/donnyboy72/rerun/blob/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5/docs/assignment-12/AI-Use-Log.md) preserves the assistant's initial mistakes and the remaining student review responsibilities.
