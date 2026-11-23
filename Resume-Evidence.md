# Resume Evidence

Evidence for the Rerun project bullets in the CSCI 360 résumé.

| Résumé bullet | Verifiable evidence |
| --- | --- |
| Implemented directed graph subtree collapse in Rerun’s Rust Viewer, verified on a 1,303-node graph, with hidden-node counts and blueprint persistence. | [Implementation commit](https://github.com/donnyboy72/rerun/commit/c0e4d4e235), [cleanup commit](https://github.com/donnyboy72/rerun/commit/7ee31d84f5), and [native demonstration with 1,303 nodes](https://github.com/donnyboy72/rerun/wiki/Final-Project:-Code-Complete#5-demonstration). |
| Fixed a native flush-ordering defect using Rust test-driven development, with 17 affected-crate tests passing after the fix and refactor. | [Failing regression](https://github.com/donnyboy72/rerun/commit/e91844fba1), [passing fix](https://github.com/donnyboy72/rerun/commit/ea5ae0246b), [refactor](https://github.com/donnyboy72/rerun/commit/c94f4fbaeb53a0320edd35d4831ee9e57c9da4c5), and [recorded results](https://github.com/donnyboy72/rerun/wiki/A7:-Automated-Testing#part-3-red-green-refactor-on-a-real-defect). |
| Generated a CycloneDX inventory of 1,305 resolved Rust components and reviewed dependency reachability. | [CycloneDX SBOM](https://github.com/donnyboy72/rerun/blob/767dceb6fe8de51ddeafed28ce687d3dc37d9b8b/docs/sbom.json), [analysis and verification](https://github.com/donnyboy72/rerun/wiki/Security-Analysis#part-6-supply-chain-and-dependency-analysis), and [loopback default commit](https://github.com/donnyboy72/rerun/commit/d37c4dc1c8277f38e6a1fb376688e93407646565). |
| Opened upstream PR #12991 to add view-container cloning in Rust, giving copied layouts independent view and container IDs. | [Open upstream pull request](https://github.com/rerun-io/rerun/pull/12991) and [Prototype implementation](https://github.com/donnyboy72/rerun/commit/84b6da89946a7826625f038fd3c805622d9a3c92). |
