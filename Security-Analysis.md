# Security Analysis

This analysis examines a developer running the native Rerun Viewer, receiving SDK streams, opening local or downloaded recordings and models, and optionally using the web Viewer.
The main concern is that data and executable code enter through different trust boundaries but can ultimately consume the same workstation's resources and privileges.
The implemented control is a loopback default for the local recording server, with explicit opt-in for remote streaming.

**Status, November 4, 2026:** the loopback control is implemented, and the diagram sources and SBOM have been committed locally under `docs/`.
The commits must be pushed before their GitHub links can be used for submission.
No public deployment was tested and no upstream PR or issue was opened.

## Scope and evidence

Code baseline: [`1a2677e0da461965ff7c910c4ae3cd8fed13411a`](https://github.com/donnyboy72/rerun/tree/1a2677e0da461965ff7c910c4ae3cd8fed13411a).
Source links below use that immutable baseline; historical fixes use their own commits.
The existing [Requirements and Use Cases](Requirements-and-Use-Cases) supplies Log Time Aware Data, Save Recording File, and Explore Recording Over Time.
This analysis expands those with Receive Live Recording, Import External Model, and Build and Install Rerun.

Assets are recording confidentiality and integrity, Viewer availability, workstation files and credentials, and release artifact integrity.
Attacker roles are a network peer able to reach the proxy, a supplier of an untrusted model, and someone able to place or replace an importer in a searched `PATH` directory.
A remote Internet attacker is not assumed to have access through a firewall, and a malicious recording alone is not assumed to install an executable.
Rerun Cloud account isolation and its hosted backend are outside this deployment scope.

All OWASP mappings use [OWASP Top 10 **2021**](https://owasp.org/Top10/2021/), matching the assignment's A06 and A08 names.
Likelihood ratings are qualitative for this scenario, not measured exploit probabilities.

## Part 1 Misuse case diagram

### Original use case diagram

The starting point is the use case diagram from [Requirements and Use Cases](Requirements-and-Use-Cases).
It shows the normal logging, saving, and exploration behavior that the security analysis builds on.

<img width="619" height="369" alt="Original Rerun use case diagram from Requirements and Use Cases" src="https://github.com/user-attachments/assets/59b250e9-1b72-4d43-b412-17df7699700d" />

### Extended misuse case diagram

The diagram below retains those normal use cases and adds live recording, external model import, and the build workflow, together with the attacker goals that threaten them and the proposed controls.

```mermaid
flowchart LR
    developer[Developer or analyst]
    attacker[Attacker: reachable peer or malicious supplier]
    maintainer[Maintainer]
    subgraph Rerun and build workflow
        log([Log time aware data])
        save([Save recording file])
        explore([Explore recording over time])
        live([Receive live recording])
        import([Import external model])
        build([Build and install Rerun])
        steal([MC1 Read or inject recording data])
        exhaust([MC2 Exhaust resources through model parsing])
        execute([MC3 Execute an untrusted importer])
        supply([MC4 Substitute a build dependency or artifact])
        local[Loopback default and explicit remote access]
        budget[Parser limits and isolation]
        approve[Explicit trusted importer registration]
        attest[Verified build provenance]
    end
    developer --> log
    developer --> save
    developer --> explore
    developer --> live
    developer --> import
    maintainer --> build
    attacker --> steal
    attacker --> exhaust
    attacker --> execute
    attacker --> supply
    steal -->|threatens| live
    steal -->|threatens| log
    exhaust -->|threatens| explore
    exhaust -->|threatens| import
    execute -->|threatens| import
    supply -->|threatens| build
    local -->|mitigates| steal
    budget -->|mitigates| exhaust
    approve -->|mitigates| execute
    attest -->|mitigates| supply
```

The loopback default is implemented; the other controls remain proposals.
Editable source: [docs/security-misuse-cases.mmd](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/docs/security-misuse-cases.mmd).
This link becomes accessible after the documentation commit is pushed.

## Part 2 Fully dressed misuse cases

### MC1 Read or inject recording data through a reachable proxy

**Attacker and goal:** a peer on a reachable network wants to obtain private recording data or add observations that the analyst did not authorize.

**Preconditions:** the recording proxy is listening on a reachable interface; firewall and network routing permit the connection; the attacker can speak the proxy protocol.
There must be recording data available for the read consequence.
The attacker need not be a web page: browser CORS restrictions do not authenticate a native client.

**Attack scenario:**

1. The developer starts a Viewer with its recording proxy and logs data from an SDK.
2. The attacker connects to the proxy through an exposed interface.
3. The attacker requests the recording stream or submits structurally valid log messages.
4. The proxy subscribes the reader or accepts the messages without a per-client identity decision in these handlers.
5. The attacker receives available recording data, or the analyst receives attacker-supplied observations.

**Intervention points:** at step 1, the CLI listener owner should default this local workflow to loopback; at step 2, a firewall or explicit authenticated remote gateway can reject the peer; at steps 3–4, server-side read/write authorization should distinguish permitted producers and consumers.
The server owns authorization because the client SDK is controlled by the requester.

**Consequence:** confidentiality loss for read access, integrity loss for injected data, and possible availability loss from excess traffic.
This does not imply arbitrary code execution or access to every workstation file.

**Evidence:** [CLI bind default](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/top/rerun/src/commands/entrypoint.rs#L159), [proxy registration](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/data_flow/re_grpc_server/src/lib.rs#L425), and [write/read handlers](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/data_flow/re_grpc_server/src/lib.rs#L1348).
These support a conditional architectural exposure; no connection to anyone else's server was attempted.

### MC2 Exhaust resources while an analyst opens a COLLADA model

**Attacker and goal:** a model supplier wants to occupy a parsing thread and interrupt analysis.

**Preconditions:** the Viewer build supports COLLADA import; the affected `quick-xml` 0.36.2 path is present; the analyst opens or otherwise loads the supplied model.
This local scenario requires user interaction, unlike some server deployments described in the advisory.

**Attack scenario:**

1. The attacker supplies an XML model containing an unusually large number of attributes on a start tag.
2. The analyst opens the model through the normal import workflow.
3. Rerun's COLLADA loader passes the model to `dae_parser::Document::from_reader`.
4. `dae-parser` constructs a `minidom-14` element tree; attribute iteration reaches `quick-xml`'s default duplicate-name checking.
5. Attribute processing consumes excessive CPU and delays completion of the import.

**Intervention points:** at step 2, an importer can enforce conservative input and concurrency budgets; before step 4, use a dependency chain containing the fixed parser; at steps 3–5, process isolation with enforceable CPU and memory limits can contain the effect.
A timeout waiting on I/O alone cannot interrupt a CPU-bound parser loop.
Parser-level complexity control belongs in the parser; the importer owns admission and isolation policy.

**Consequence:** lost analysis time and an occupied worker; complete UI freeze, process death, and unsaved-data loss are possible deployment consequences, not demonstrated outcomes here.

**Evidence:** [COLLADA loader](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/viewer_support/re_renderer/src/importer/dae.rs#L102), locked `dae-parser` 0.11.0 → `minidom-14` 0.17.0 → `quick-xml` 0.36.2, and [RUSTSEC-2026-0194](https://rustsec.org/advisories/RUSTSEC-2026-0194.html).
Dependency implementations were inspected in the locally cached crate source; no malicious model was generated or executed.

## Part 3 Trust boundaries and attack surface

```mermaid
flowchart LR
    subgraph Untrusted sources
        peer[Network SDK client or peer]
        browser[Browser and web origin]
        files[Local or downloaded model and recording]
    end
    subgraph Workstation process
        proxy[gRPC recording proxy]
        decode[Importers and decoders]
        store[Recording store and Viewer]
        control[Loopback-only Viewer control]
    end
    subgraph Separate executable
        plugin[External importer from PATH]
    end
    subgraph Local storage
        disk[Saved RRD file]
    end
    subgraph External supply chain
        registry[Package registries and action repositories]
        ci[Pixi and CI build environment]
        artifact[Release artifact]
    end
    peer -->|1 recording messages and requests| proxy
    browser -->|2 grpc-web requests and Origin| proxy
    files -->|3 file bytes| decode
    proxy -->|4 protobuf and Arrow data| decode
    decode -->|5 decoded chunks| store
    store -->|6 selected path and recording bytes| disk
    decode -->|7 file path and CLI arguments| plugin
    plugin -->|8 stdout RRD bytes| decode
    peer -->|9 Viewer-control requests| control
    registry -->|10 packages and build actions| ci
    ci -->|11 release bytes and claimed source revision| artifact
    artifact -->|12 installed executable| store
```

Subgraphs separate network/data provenance, process execution, storage, and build provenance domains.
Crossings 4 and 5 mark transitions from received representation to decoded and application data, not separate OS sandboxes.
The in-memory recording store shares the Viewer process; it is not an independently authenticated database.
There is no invented authenticated application path: crossing 9 has a network-location check, while the scoped proxy handlers have no user identity check.

| Crossing | Validation and owner | Finding or limitation |
| --- | --- | --- |
| 1 | Tonic decodes messages; `MessageProxy::write_messages` rejects absent `log_msg` and absent message variants; table writes require ID and data. | Structural validity is checked; producer/consumer identity is not checked in these handlers. |
| 2 | `re_grpc_server::cors_layer` checks browser Origin against default and configured patterns. | Restricts browser cross-origin access; does not authorize native clients. |
| 3 | File-format importers and recording decoders parse content. COLLADA IDs receive preprocessing in `dae.rs`. | Format checks do not establish that content is benign; vulnerable parser complexity remains relevant. |
| 4 | Tonic has a maximum decoded message size; transport conversion decodes incoming data. | The configured maximum is `u32::MAX`, about 4 GiB; this is not a practical small-message admission budget. Actual peak allocation was not measured. |
| 5 | Chunk/store APIs enforce representation requirements; history eviction and Viewer memory controls manage retained data. | Retained-history limits should not be assumed to cap every intermediate parser or decoder allocation. |
| 6 | File sink and OS enforce write success and filesystem permissions. | The caller chooses the destination; no separate application user authorization boundary was identified. |
| 7 | External importer discovery checks executable status and filename prefix, selecting by PATH order. | No publisher signature, hash allowlist, or sandbox check appears in the examined launch path. An attacker must first influence an executable or searched directory. |
| 8 | `Decoder::decode_eager` parses importer stdout as RRD; incompatible exit status is handled. | Valid RRD output does not establish that the child process was trustworthy. |
| 9 | `LoopbackOnly` checks peer address; HTTP counterpart protects additional local routes. | Localhost is a location control, not an individual OS-user identity. It is stronger than the recording proxy's unguarded handlers. |
| 10 | Cargo/Pixi lockfiles pin dependency resolution; release workflow pins setup-pixi and checkout actions to SHAs and Pixi to v0.78.0. | Reproducible selection reduces drift; it does not prove upstream code or a compromised build runner is trustworthy. |
| 11 | Examined release workflow publishes built packages; no explicit Sigstore/SLSA/attestation step found in inspected workflow and CI script search. | Source-to-binary provenance was not established. Token permission alone is not an attestation. |
| 12 | Installer and OS controls depend on installation method. | No end-to-end consumer verification procedure was established for the inspected release assets. |

**Trust that should be verified:** importer discovery equates an executable name on `PATH` with permission to execute during data loading.
If a less-trusted directory supplies a matching executable, the child runs with the developer's process privileges before valid output proves anything about its behavior.
Explicit importer registration and clear execution consent belong at crossing 7, before `Command::spawn`.
This is a conditional trust-design risk, not a claim that a file alone bypasses OS permissions.

Relevant implementation: [external importer discovery and launch](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/data_flow/re_importer/src/importer_external.rs), [proxy and loopback controls](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/crates/data_flow/re_grpc_server/src/lib.rs), and [release workflow](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/.github/workflows/reusable_release_crates.yml).
Editable source: [docs/security-trust-boundaries.mmd](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/docs/security-trust-boundaries.mmd), accessible after the documentation commit is pushed.

## Part 4 Threat model

| ID and asset | STRIDE and OWASP 2021 | Likelihood and impact | Architectural mitigation |
| --- | --- | --- | --- |
| T1 Recording confidentiality and integrity | Information disclosure and tampering; A01 Broken Access Control, with A05 Security Misconfiguration relevant to listener exposure. | Medium when the workstation is on a reachable shared network; low for remote peers when properly firewalled. High impact if recordings contain private images or observations used for decisions. | Default local Viewer CLI bind to loopback in `crates/top/rerun/src/commands/entrypoint.rs`; reconcile SDK launch behavior in `crates/top/re_sdk/src/spawn.rs`. Explicit remote mode should use server-owned read/write authentication and authorization. Defends crossing 1 and MC1. |
| T2 Viewer analysis availability | Denial of service; A06 Vulnerable and Outdated Components, with A04 Insecure Design relevant to unbounded parsing. | Medium when third-party models are opened; lower for exclusively self-generated data. Medium to high availability impact depending on isolation and recovery. | Upgrade the COLLADA dependency chain to a fixed quick-xml version; apply importer admission limits and isolated parsing around `crates/viewer_support/re_renderer/src/importer/dae.rs`. A store eviction policy is too late to control parser CPU. Defends crossing 3 and MC2. |
| T3 Workstation files, credentials, and process integrity | Tampering and information disclosure; elevation of privilege only across the intended data-to-code trust boundary, not demonstrated OS privilege escalation. A08 Software and Data Integrity Failures. | Low to medium because attacker control of an importer or PATH location is a prerequisite. High impact because the importer executes as the developer. | Require explicit trusted importer registration before launch in `crates/data_flow/re_importer/src/importer_external.rs`; consider restricted subprocess credentials, filesystem access, and environment. Defends crossing 7 and MC3. |

Priority is T1 for the approved local-streaming workflow: the listener owner can reduce network exposure before any recording enters the process.
If the developer regularly opens third-party COLLADA models, T2 may deserve equal or higher priority.

## Part 5 Reported and fixed security history

The project's [security policy](https://github.com/donnyboy72/rerun/blob/1a2677e0da461965ff7c910c4ae3cd8fed13411a/SECURITY.md) requests private reporting rather than public vulnerability issues.
An empty public security-label search is therefore not evidence that no security bugs exist.
The following fixes are supported by repository history; the second also has a public merged PR linked to a Dependabot alert.

### H1 Overly permissive browser access to the Viewer proxy

[Fix commit 8baa142ffc](https://github.com/rerun-io/rerun/commit/8baa142ffc5e81a8574e6bc9629d35d012036af9), April 7, 2026, states that previously any website could call Viewer gRPC functions.
The patch replaced unrestricted CORS with an Origin predicate and configurable allowed origins, propagating the option through server and SDK interfaces.
Architectural root cause: the browser-origin boundary was treated as universally trusted at the shared transport layer.
The fix is structural for browser access because it centralizes policy in the server layer rather than patching one Viewer command.
It remains narrower than client authentication: native clients do not obtain identity from CORS, and overly broad configured origins could weaken the boundary again.
Mapping: A05 Security Misconfiguration and A01 Broken Access Control.
This is a maintainer-documented fixed issue; no separate public initial report or CVE was identified for it.

### H2 Vulnerable Requests versions in Python examples

[PR 2426](https://github.com/rerun-io/rerun/pull/2426), merged June 14, 2023, explicitly fixes Dependabot alert 13 and changes multiple example requirements from older or unconstrained Requests to `requests>=2.31,<3`.
[CVE-2023-32681 / GHSA-j8r2-6x86-q33q](https://github.com/advisories/GHSA-j8r2-6x86-q33q) affects Requests `>=2.3.0,<2.31.0`.
In authenticated-proxy configurations, redirect handling could attach proxy credentials to a request reaching the destination server.
Architectural root cause: credentials for one network principal crossed into a different principal's request during redirect reconstruction.
Rerun's remediation was a dependency constraint update, not a redesign of its networking layer.
The same class can recur in separately pinned examples or future network dependencies without coordinated dependency review.
Mapping: A06 Vulnerable and Outdated Components; the underlying failure is confidential credential disclosure.
This is historical example-environment exposure, not a claim that the current native Viewer uses vulnerable Requests.
The public PR does not expose the private alert detail; the advisory correspondence is supported by the patched version and date, not direct access to alert 13.

## Part 6 Supply chain and dependency analysis

### SBOM scope and counts

Syft **1.55.0** generated `docs/sbom.json` in CycloneDX JSON format from the root Cargo lockfile.
Only the Rust lockfile cataloger was selected; `.git`, build targets, `.pixi`, and `.venv` were excluded.
This is a Rust workspace inventory, including resolved build, test, optional, and platform dependencies; it is not a claim that every package ships in one native executable.
Python, JavaScript, Conda/Pixi environment packages, and installed tool binaries are outside this SBOM and remain an inventory limitation.

**Direct external dependency names: 346. Total SBOM components: 1,305.**
Direct count comes from distinct external package names in `cargo metadata --offline --no-deps --format-version 1` across workspace members, including normal, build, development, and target-specific declarations.
The SBOM counts resolved package/version entries, including transitive dependencies and multiple versions, so it is larger than the direct-name count.

Reproduction from the repository root:

```sh
syft scan dir:. --override-default-catalogers rust-cargo-lock-cataloger \
  -o cyclonedx-json=docs/sbom.json \
  --exclude '**/.git/**' --exclude '**/target/**' \
  --exclude '**/.pixi/**' --exclude '**/.venv/**'
cargo metadata --offline --no-deps --format-version 1 > /tmp/rerun-security-metadata.json
jq '[.packages[].dependencies[] | select(.source != null) | .name] | unique | length' /tmp/rerun-security-metadata.json
jq '.components | length' docs/sbom.json
```

Syft completed successfully; update-check DNS and cache-permission warnings did not prevent generation.
All component location properties identify `/Cargo.lock`.
The SBOM is committed as [docs/sbom.json](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/docs/sbom.json) in documentation commit `767dceb6fe`, with message `A5: Add security analysis and misuse cases`.
The link becomes accessible after the commit is pushed.

### Known vulnerability and reachability

The SBOM includes quick-xml **0.36.2**, **0.39.4**, and **0.41.0**.
[RUSTSEC-2026-0194](https://rustsec.org/advisories/RUSTSEC-2026-0194.html), opened and read for this analysis, describes quadratic duplicate-attribute checking in releases before **0.41.0**.
The affected property is **availability**.
The confirmed source path is Rerun's `load_dae_from_buffer_inner` → `dae_parser::Document::from_reader` → `Document::from_xml_reader` → `minidom-14::Element::from_reader` → `build_element` → `event.attributes()` with default checks.
The local cached `dae-parser` 0.11.0 and `minidom-14` 0.17.0 sources were inspected, including the default attribute iteration.
This establishes source-level reachability when the COLLADA feature is built and a model is imported; no exploit or runtime impact measurement was performed.

The second opened advisory, [RUSTSEC-2026-0195](https://rustsec.org/advisories/RUSTSEC-2026-0195.html), affects namespace-resolving `NsReader` before **0.41.0**, causing unbounded namespace allocation and threatening **availability**.
The COLLADA path examined above uses a plain Reader, so that path does **not** establish reachability for this second advisory.
Likewise, `urdf-rs` 0.10.0 imports through `xml::Element` and `serde_xml_rs`, while its visible quick-xml call serializes output; package membership alone does not prove an affected `NsReader` call.
No affected namespace-reader call path has been established in this review.

The repository's `deny.toml` already acknowledges these advisories and records upstream version constraints.
Its statements about parser exposure were treated as leads and checked against code rather than accepted as proof.
A fixed 0.41.0 copy elsewhere in the tree does not replace the vulnerable 0.36.2 copy.
Mapping: **A06 Vulnerable and Outdated Components**.
No automated OSV or cargo-audit scan was run; these findings came from opened advisories, lockfile versions, repository policy, and source inspection.

### Pixi and build provenance

Pixi is relevant as a build-environment dependency, not an automatically reachable Viewer runtime parser.
`pixi.toml`, `pixi.lock`, Cargo lockfiles, and SHA-pinned workflow actions reduce uncontrolled resolution changes.
The examined crate-release workflow pins setup-pixi to a commit and Pixi to **v0.78.0**.
No Pixi vulnerability is asserted without an advisory and version match.

The public latest-release API returned **0.40.0** during this review.
Its listed assets include native executables, wheels, SDK archives, and third-party notices; no `.sig` or `.intoto.jsonl` asset was listed.
Searches of checked-out workflow and CI scripts found no explicit `cosign`, `sigstore`, `slsa`, or attestation publishing step.
The workflow's `id-token: write` permission is not proof that it produces attestations.
These observations do not rule out registry-hosted attestations, embedded platform signing, or a separate release system; those were not verified.
Consequently, this review **has not established a consumer-verifiable binding between a downloaded artifact and its claimed source commit**.
Release evidence: [0.40.0 release](https://github.com/rerun-io/rerun/releases/tag/0.40.0) and the pinned workflow linked above.
Mapping: **A08 Software and Data Integrity Failures**.

**Recommended process change:** generate and publish signed artifact-digest/source-commit build attestations from the release job using a protected CI identity, and document consumer verification.
Maintainers would need to configure workflow permissions and trusted release identities, retain provenance with every artifact, test verification, and maintain the workflow when packaging changes.
The cost is engineering and ongoing release maintenance; no measured dollar or time estimate is available.
Attestation improves traceability but does not make a vulnerable dependency safe.

## Part 7 Implemented control

The control is committed locally as [d37c4dc1c8](https://github.com/donnyboy72/rerun/commit/d37c4dc1c8277f38e6a1fb376688e93407646565), with message `A5-Fix: Default recording listeners to loopback in Rerun CLI`.
The commit link becomes accessible after the code is pushed.
The control changes the default bind address for the local Viewer from all IPv4 interfaces to the IPv4 loopback interface.
Remote listening remains possible through an explicit `--bind` value.

### Before and after

| File | Before | After |
| --- | --- | --- |
| Native CLI listener argument | [entrypoint.rs line 162](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/crates/top/rerun/src/commands/entrypoint.rs#L162) | [entrypoint.rs line 164](https://github.com/donnyboy72/rerun/blob/d37c4dc1c8277f38e6a1fb376688e93407646565/crates/top/rerun/src/commands/entrypoint.rs#L164) |
| Reusable SDK CLI arguments | [clap.rs line 89](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/crates/top/rerun/src/clap.rs#L89) | [clap.rs line 92](https://github.com/donnyboy72/rerun/blob/d37c4dc1c8277f38e6a1fb376688e93407646565/crates/top/rerun/src/clap.rs#L92) |

In `crates/top/rerun/src/commands/entrypoint.rs`, the relevant CLI declaration changed from:

```rust
#[clap(long, default_value = "0.0.0.0")]
bind: IpAddr,
```

to:

```rust
#[clap(long, default_value = "127.0.0.1")]
bind: IpAddr,
```

The architectural effect can be shown as a before-and-after view:

```mermaid
flowchart LR
    peer[Other computer]
    sdk[Local SDK]
    proxy[gRPC recording proxy]
    viewer[Viewer and recording store]
    subgraph Before: 0.0.0.0
        peer -->|network interface reachable| proxy
        sdk -->|localhost| proxy
        proxy --> viewer
    end
```

```mermaid
flowchart LR
    peer[Other computer]
    sdk[Local SDK]
    proxy[gRPC recording proxy]
    viewer[Viewer and recording store]
    subgraph After: 127.0.0.1
        sdk -->|loopback only| proxy
        proxy --> viewer
    end
    peer -.->|direct network connection blocked by default| proxy
```

The first diagram corresponds to the old `default_value = "0.0.0.0"`.
The second corresponds to the new `default_value = "127.0.0.1"`.
The explicit command `--bind 0.0.0.0` still restores the old network exposure when a user intentionally needs remote streaming.

The same default changed in the reusable `RerunArgs` definition in `crates/top/rerun/src/clap.rs`, so applications embedding that argument set receive the same local-safe default.
The accompanying help text explains that `--bind 0.0.0.0` or another address is an explicit choice to listen on additional interfaces.

### Crossing defended

This control defends **crossing 1**, the arrow from **Network SDK client or peer** to the **gRPC recording proxy** in the Part 3 diagram.
With the default address `127.0.0.1`, a peer on another machine cannot directly reach that listener through the workstation's network interfaces.
The local SDK can still connect through localhost.
This reduces the attacker's ability to begin MC1; it does not validate the message after connection.

### What this control does not fix

The control does not authenticate programs already running on the workstation, provide per-client read/write permissions, protect a server deliberately started with `--bind 0.0.0.0`, fix the quick-xml parser dependency, or sandbox external importers.
Those require separate controls.

### Verification status

Validation on November 4 used the CLI/server feature set, which compiles both changed files.
Commands below were run from the Rerun repository root.

| Command | Result |
| --- | --- |
| `pixi run rs-fmt` | Passed. |
| `cargo clippy -p rerun --no-default-features --features run,server,log_setup` | Passed, with warnings in unrelated lens and RRD code. |
| `cargo build -p rerun --no-default-features --features run,server,log_setup` | Passed. |
| `.pixi/envs/default/bin/cargo-nextest nextest run -p rerun --no-default-features --features run,server,log_setup --no-fail-fast --lib` | **11 existing tests passed, 0 failed, 0 skipped.** |

This scope covers the CLI/server library; it does not claim a complete native GUI, web, or all-features test run.
Optional GUI and media features were excluded to keep validation focused on the changed listener arguments.
The earlier no-default-features-only check did not enable those arguments and was insufficient on its own.
An initial attempt with `run,server` also lacked the logging setup feature required by existing RRD command code; enabling `log_setup` resolved that feature-selection error.

## Part 8 Presentation walkthrough

### Where to find each presentation item

| Assignment requirement | Where to open on this page | What to point to |
| --- | --- | --- |
| Show the misuse case diagram and walk through one misuse case. | [Part 1 extended diagram](#extended-misuse-case-diagram), then [Part 2 MC1](#mc1-read-or-inject-recording-data-through-a-reachable-proxy). | Developer, Receive live recording, MC1, and the arrow labeled threatens; then MC1's preconditions and numbered scenario. |
| Name the first mitigation and its architectural location. | [Part 3 trust boundaries](#part-3-trust-boundaries-and-attack-surface), [Part 4 T1](#part-4-threat-model), and [Part 7 implemented control](#part-7-implemented-control). | Arrow 1 into the gRPC proxy, row 1 of the validation table, and the implemented listener default. |
| Name the dependency risk and explain reachability. | [Part 6 known vulnerability and reachability](#known-vulnerability-and-reachability). | RUSTSEC-2026-0194, quick-xml 0.36.2, and the COLLADA import call path. |
| Show the implemented control and its crossing. | [Part 7 implemented control](#part-7-implemented-control). | Show the A5-Fix commit, before/after default, crossing 1, validation results, and remaining limitations. |

### 1 Walk through MC1

Start with the normal behavior: the developer's application uses the Rerun SDK to send observations to the recording proxy, and the Viewer displays them.
The **SDK** is the library the developer uses to log data.
The **recording proxy** is the server component that receives recording messages and makes streams available to readers.

On the diagram, point from **Developer or analyst** to **Receive live recording**, then point to **MC1 Read or inject recording data** and its **threatens** arrow.
MC1 asks what happens if a different program can use that recording service without the developer's permission.

Walk through the example in this order:

1. A developer starts the Viewer and streams private observations, such as camera images or robot measurements.
2. Another machine can reach the recording server because its interface binding, network route, and firewall permit it.
3. A program on that machine asks to read the recording or sends a correctly structured recording message.
4. The examined proxy handlers check parts of the message structure but do not check a client identity or decide whether that identity may read or write.
5. The result could be exposure of available observations or addition of misleading observations.

The important distinction is **valid data versus an authorized sender**.
A message can have the right fields and still come from someone who should not have access.
This is conditional on network reachability; the analysis does not claim that every Viewer is reachable from the Internet.

### 2 Explain crossing 1 and the first mitigation

A **trust boundary** is a point where information arrives from a source with a different level of trust.
A **crossing** is a particular data flow across that boundary.
The numbers are labels assigned in our diagram so findings and controls can refer to the same flow.
They are not port numbers, source-code line numbers, or numbered steps of MC1.

In Part 3, **crossing 1 is the arrow from Network SDK client or peer to gRPC recording proxy**, labeled **1 recording messages and requests**.
It represents another program sending requests into Rerun's recording server.
Both the intended SDK client and an unwanted peer can approach this boundary; the question is what the receiving server verifies.
Row 1 of the table explains the existing structural checks and the missing identity decision in the handlers examined.

**Loopback** is networking that stays on the same computer.
`127.0.0.1` is an IPv4 loopback address, and `::1` is its IPv6 counterpart.
`localhost` normally resolves to a loopback address.
A server that listens only on loopback accepts direct connections addressed to that local interface rather than listening on the machine's LAN interfaces.
By comparison, binding to `0.0.0.0` means listening on all IPv4 interfaces, including a Wi-Fi or Ethernet interface if present; a firewall can still block incoming traffic.

The first mitigation is: **make the local Viewer recording server listen on loopback by default, with remote listening requiring an explicit choice**.
The developer's local SDK can still connect, while a peer on another machine loses the direct LAN entry point under that default.
This reduces exposure at crossing 1.
It does not prove which local program is connecting, and forwarding or tunneling can create other access paths.

The control belongs in the **server startup/listener configuration**, where Rerun decides which address accepts connections.
The relevant files are `crates/top/rerun/src/commands/entrypoint.rs` and the SDK startup/address behavior in `crates/top/re_sdk/src/spawn.rs`.
Pointing the legitimate SDK at localhost is insufficient if the server itself still listens on every interface.
The complete remote-access solution would additionally need authentication and read/write authorization at the proxy.

### 3 Explain the dependency risk and whether it is reachable

The risk to name is **RUSTSEC-2026-0194 in quick-xml**, with affected releases before 0.41.0.
Rerun's dependency inventory contains a vulnerable **0.36.2** copy as well as other versions.
The advisory concerns excessive CPU work while checking whether an XML tag repeats attribute names.
For this presentation, describe the practical risk as **a crafted model making import take excessive processing time**, affecting availability.

**Reachable** means there is a route from an operation Rerun performs to the affected dependency function.
Finding a package in an SBOM proves its presence, but does not by itself prove that Rerun calls its vulnerable feature.
Here the source-level route is:

**Load a COLLADA model → Rerun's COLLADA loader → dae-parser → minidom-14 → quick-xml attribute checking.**

COLLADA is an XML-based 3D model format, commonly using the `.dae` extension.
The packages in the middle form a chain: Rerun uses the model parser, the model parser uses an XML element library, and that library uses quick-xml.
Part 6 records the exact functions inspected.
The conclusion is **reachable when COLLADA import support is included and a model is imported**; it is not a claim that an exploit was executed or that every Rerun session imports models.

There is also a separate namespace-memory advisory, RUSTSEC-2026-0195, but the examined plain-Reader path does not establish its reachability.
For the two-minute presentation, focus on the demonstrated attribute-checking path rather than treating both advisories as proven exposures.

### 4 Show the implemented control

The control is committed and documented in [Part 7](#part-7-implemented-control).
Show the before-and-after default and explain that `127.0.0.1` keeps the local Viewer listener on the host machine.
Use Part 7 to show:

- The actual before-and-after code, with verified file paths and line numbers.
- The `A5-Fix` commit link.
- The build and existing test commands, with their actual results.
- The connection **MC1 → T1 → crossing 1 → listener control**.
- What remains possible: access by local programs, explicitly enabled remote access without additional authentication, and unrelated model-parser or importer risks.

### Suggested two minute speaking notes

**First 35 seconds — diagram and MC1:** “Normally, my SDK sends recording data to Rerun and the Viewer displays it. MC1 reverses that use: if another machine can reach the proxy, it could request recording data or submit messages. The handlers I examined validate message structure but do not identify who is allowed to read or write. The attack depends on the server being reachable.”

**Next 30 seconds — first mitigation:** “Crossing 1 is this arrow from a network client into the recording proxy. I changed the local server's default to loopback, meaning connections stay on the same computer. That control belongs where the server creates its listener, not just where the SDK chooses a destination. Remote streaming remains an explicit opt-in.”

**Next 30 seconds — dependency:** “I found RUSTSEC-2026-0194 in quick-xml 0.36.2. A crafted XML model can cause excessive CPU work during attribute checks. It is reachable through Rerun's COLLADA loader, dae-parser, and minidom-14 when model import is used. I verified the source path, but did not run an exploit.”

**Final 25 seconds — implemented control:** “I changed the default from listening on every IPv4 network interface to listening only on the same computer. This defends crossing 1 and reduces the remote entry point for MC1. The CLI/server build succeeded and all 11 existing tests in that configuration passed. Local programs can still connect, and deliberately remote servers need authentication.”

Show the A5-Fix diff and the before/after diagrams while explaining the control.
Push the local commits before presenting so the linked code and documentation can be opened online.

## Submission checklist

- [x] Misuse case diagram with four misuse cases and labeled relationships.
- [x] Two fully dressed misuse cases.
- [x] Numbered trust-boundary diagram and validation inventory.
- [x] Three threat-model entries with assets, classifications, ratings, and component owners.
- [x] Two historical fixes, with evidence qualifications stated.
- [x] Tool-generated Rust SBOM and explicit inventory scope.
- [x] Dependency advisory links and source-level reachability analysis.
- [x] Provenance review with limitations and process recommendation.
- [ ] Student review of analysis and diagram semantics.
- [x] Repository documentation commit containing diagram sources and SBOM: `767dceb6fe`.
- [x] A5-Fix commit, before/after, successful CLI/server build, and 11 passing existing tests: `d37c4dc1c8`.
- [ ] Push the local repository and wiki commits, then verify submission links.
- [ ] Rehearsal and final wiki link submission on OAKS.

## AI Use Log

| Date | Tool | How AI Was Used | Verification Performed |
| --- | --- | --- | --- |
| 2026-10-22 | OpenAI Codex | Read the assignment and prior use cases; proposed and drafted misuse cases, trust boundaries, threat model, historical fixes, dependency analysis, and a proposed control. Generated diagram source and an SBOM. | Inspected pinned local source, Git history and diffs, GitHub public PR/commit/release API records, opened RustSec and GitHub advisories, and traced cached dependency source. Syft 1.55.0 generated CycloneDX; Cargo metadata and jq produced counts. No exploit, public-server test, code control, or control test was run. Student review remains pending. |
| 2026-11-03 | OpenAI Codex | Expanded the presentation walkthrough with section links, a concrete MC1 scenario, definitions of crossing 1 and loopback, dependency reachability explanations, and timed speaking notes. | Matched the explanations to the existing analysis and diagram labels. Kept the loopback control explicitly proposed and Part 7 incomplete. No application code or repository artifacts were changed for this update. |
| 2026-11-04 | OpenAI Codex | Implemented the loopback default in the native CLI and reusable argument definition, and updated Part 7 and the presentation walkthrough to show the before/after control and its crossing. | Rust formatting check and `cargo check --manifest-path rerun/Cargo.toml -p rerun --no-default-features` completed successfully. No completed test result is claimed. Code remains uncommitted for student review. |
| 2026-11-04 | OpenAI Codex | Created the authorized A5 documentation and A5-Fix code commits; updated wiki status, commit links, before/after line references, and presentation notes. | Validated CycloneDX JSON with 1,305 components. Ran Pixi formatting, Clippy, a CLI/server library build, and nextest with `run,server,log_setup`: 11 existing tests passed. The commits remain local pending push. |
