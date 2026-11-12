# A7: Automated Testing

This assignment tests existing behavior in Rerun's Python SDK and applies Red, Green, Refactor to a real startup defect.
The three characterization targets control Python log forwarding, recording destination selection, and SDK-wide strict-mode configuration.
No new features were added.

**Status:** all four assignment commits are published in this fork's `main`, and the complete Python unit suite passes with **1,031 passed and 4 skipped**.
The broader Python SDK suite has **1,583 passed, 2 failed, and 16 skipped**; the same two headless Viewer failures reproduce in the matched baseline.
No upstream PR or issue was opened.

## Scope and evidence

The code baseline is [`151102da35`](https://github.com/donnyboy72/rerun/tree/151102da35b14cd3c4c46040c27478c438229aa9).
The final implementation is [`9b6e787973`](https://github.com/donnyboy72/rerun/tree/9b6e787973cb52af20bc3272aa1fdfed07e37753).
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

The three targets had no dedicated automated assertions for the selected behaviors in the pre-assignment baseline.
This does not mean that their modules were never imported or their functions were never called.
No production code was changed to make characterization possible.

### How existing tests were checked

The maintainer's guidance for the earlier Rust `duplicate.rs` change identifies two places to check: tests inside the production file under `#[cfg(test)] mod tests`, and integration tests in the crate's `tests/` directory.
Tests can also be declared in a separate source module, so checking directory names alone is insufficient.
The audit checked the original source and repository test references at baseline `151102da35`, rather than treating the new assignment tests as pre-existing evidence.

These three targets are Python code, so Rust's `#[cfg(test)]` syntax does not apply to them.
Their new tests follow the SDK's existing pytest convention in `rerun_py/tests/unit/`.
For a Rust target, the maintainer's preferred same-file test module or the crate's integration-test directory would be used instead.

| Target | Existing evidence checked at the baseline | Behavior lacking dedicated automated assertions | New test location |
| --- | --- | --- | --- |
| `LoggingHandler` | Its production module, Python SDK tests, repository test scripts, and references to the class and module. Examples and a documentation snippet use the handler. | Formatted text, path conversion, severity mapping, empty/custom-level input, and formatting failure. | `rerun_py/tests/unit/test_logging_boundaries.py` |
| `script_setup` | Its production module, SDK tests, and repository test scripts. Interactive release-checklist and visualization scripts call it. | Sink routing and arguments, headless/default behavior, conflicting-flag precedence, and connection-error propagation. | `rerun_py/tests/unit/test_logging_boundaries.py` |
| `default_strict_mode` | Its production module, references to `RERUN_STRICT`, and existing strict-mode and exception tests. Importing the SDK already exercises its default path. | Parsing all documented environment values, missing/invalid settings, preservation of the initialized fallback, and fresh-import failure. | `rerun_py/tests/unit/test_strict_mode_environment.py` |

Existing [`test_exceptions.py`](https://github.com/donnyboy72/rerun/blob/151102da35b14cd3c4c46040c27478c438229aa9/rerun_py/tests/unit/test_exceptions.py) checks strict-mode exception handling, but does not test `RERUN_STRICT` environment parsing.
The [`release checklist`](https://github.com/donnyboy72/rerun/blob/151102da35b14cd3c4c46040c27478c438229aa9/tests/python/release_checklist/main.py) calls `script_setup` as part of an interactive application; it does not assert the routing cases added here.
The assignment therefore adds characterization for these specific gaps rather than claiming that all logging, startup, or strict-mode functionality lacked tests.

### Component 1 Python logging handler

[`LoggingHandler`](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/rerun_sdk/rerun/_logging_handler.py#L8) bridges Python's logging system into Rerun.
Incorrect conversion can change where a message appears or lose its severity.

- **Normal:** a formatted warning preserves its message, maps `WARNING` to `WARN`, and converts the module name into an entity path with the configured prefix.
- **Boundary:** an empty message, custom severity, and absent prefix retain their current behavior.
- **Failure:** invalid message-format arguments raise `TypeError`, and no record is forwarded.

The [handler tests](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/tests/unit/test_logging_boundaries.py#L49) retain real `LogRecord` and `TextLog` objects while replacing the outgoing log call.

### Component 2 Script startup and recording destinations

[`script_setup`](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/rerun_sdk/rerun/_script_helpers.py#L68) initializes recording state and selects stdout, a server, a connection, a file, or a spawned Viewer.
The selected destination matters because a small precedence change can redirect recording data.

- **Normal:** startup selects each requested sink and forwards the expected arguments and blueprint.
- **Boundary:** headless operation creates no sink, default startup spawns a Viewer, and conflicting flags preserve the existing stdout-first precedence.
- **Failure:** a connection error propagates without silently spawning a fallback Viewer.

The [startup tests](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/tests/unit/test_logging_boundaries.py#L99) use real argument parsing and replace operations that would access the network, filesystem, or GUI.

### Component 3 Strict-mode environment configuration

[`default_strict_mode`](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/rerun_sdk/rerun/error_utils.py#L22) controls whether SDK misuse raises an exception or produces a warning.

- **Normal:** all eight documented environment values produce the corresponding Boolean, including mixed-case input.
- **Boundary:** an absent setting returns false even if the current global mode is true.
- **Failure:** invalid, empty, and whitespace-padded settings print the diagnostic and preserve the already initialized mode.

These [characterization tests](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/rerun_py/tests/unit/test_strict_mode_environment.py#L12) describe behavior after import.
The fresh-import defect is tested separately in Part 3.

### Additional column-validation tests

Five additional cases check matching column data, empty input, component-only input, and mismatched timeline or component lengths.
`build_column_args` already had substantial indirect coverage, so it is not counted among the three previously untested targets.
The characterization commit contains **31 cases**, including these five additional cases.

Commit: [A7-Tests `7989b769a5`](https://github.com/donnyboy72/rerun/commit/7989b769a5).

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

### Whether the defect is worth reporting upstream

The startup defect is worth reporting because a configuration typo prevents the entire SDK from importing.
It has a small reproducible case and a minimal fix.
No upstream issue or PR has been opened; the implementation is published only in this fork.

## Part 5 Write-up

### What testing revealed about the architecture

The SDK separates Arrow conversion from recording and Viewer operations, but short boundary functions still hide global state and external effects.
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
The student's personal assessment of AI use still needs review.

### Component least comfortable to change without tests

`script_setup` is the component least comfortable to change without tests because a small precedence change can redirect recordings, create a file, or launch a Viewer instead of respecting headless operation.
The new tests pin those decisions down, while integration-suite limitations prevent claiming every external operation is verified.
This judgment should be reviewed by the student before submission.

## Part 6 In-class presentation walkthrough

Two minutes, no slides, using GitHub and this wiki.

| Time | What to show | What to explain |
| --- | --- | --- |
| 0:00–0:35 | Part 3 Red commit and captured failure output. | A fresh process reveals an undefined fallback that an imported-state test misses. |
| 0:35–1:00 | Green commit and passing unit-suite output. | One initialization line fixes startup and preserves existing valid-value behavior. |
| 1:00–1:25 | Part 2 startup connection-error test. | Real argument parsing is retained; external recording operations are isolated. |
| 1:25–1:45 | Refactor commit. | Early returns simplify the parser while tests remain unchanged. |
| 1:45–2:00 | Testing Evolution and AI assessment. | The assistant confused missing direct tests with missing coverage; coverage alone does not prove assertions. |

The full [demo notes](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/Demo.md) provide additional speaking guidance.
Use the actual commit links in this page for the four submission links.

## Submission checklist

- [x] Three existing behavioral targets characterized with normal, boundary, and failure cases.
- [x] A7-Tests commit published in this fork.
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

The [detailed AI Use Log](https://github.com/donnyboy72/rerun/blob/9b6e787973cb52af20bc3272aa1fdfed07e37753/docs/assignment-12/AI-Use-Log.md) preserves the assistant's initial mistakes and the remaining student review responsibilities.
