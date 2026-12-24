# FreeBIRDHub v0.9.3

Use tag `v0.9.3` with the [FINREP workspace](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/tree/v0.9.3). The workspace, its 18 transitive content modules and `default-test-suite-eil-67-modular` are coordinated at this version; dependency manifests pin the exact release commits.

This release includes the F04.01 parent cube-link repair already published in `freebird.eil67.transformations.f-04-01`. Existing CSVs, calculation code and test fixtures retain their GitHub main baseline bytes. Report-package release labels and dependency metadata are updated. See `FREEBIRDHUB_V0_9_3_RELEASE.json` for this repository's baseline. End-to-end demo validation is performed after publication.

## Earlier release documentation

# FreeBIRDHub v0.9.2

This repository belongs to the [FINREP workspace](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/tree/v0.9.2). Use tag `v0.9.2`. The workspace and its 18 transitive content modules use `v0.9.2`, with exact dependency commit pins.

This release preserves the content at `c9c0fb0341082190e08b082beede55eff005ec8e` on `main`. Content payloads are unchanged except for report-package release labels; registered hashes and row counts are refreshed from the preserved content. Historical provenance and existing tags are retained. Separately listed software and test-suite versions remain pinned to their previous releases.

See `FREEBIRDHUB_V0_9_2_RELEASE.json` for the release baseline. Repository resolution and content integrity are checked; FINREP calculations are not rerun for this version-only release.

## Earlier release documentation

# FreeBIRDHub v0.9.1

This repository is part of the [FINREP workspace](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/tree/v0.9.1) release. Use tag `v0.9.1`. Content is copied from `https://github.com/RBirdwatcher/freebird.eil67.reference-definitions.shared` at `43e999cf7b8f4fd36384d56f3af31cfa0cec67c7` on `feat/match_ecb_file_headers` (content version `v9.7.0-ecb68.1`). All selected content dependencies use FreeBIRDHub v0.9.1 tags and exact commit pins. BIRD 6.8 CSVs, calculation code and fixtures retain their source bytes. See `FREEBIRDHUB_V0_9_1_COPY.json` for provenance.

## Source release history

# freebird.eil67.reference-definitions.shared

Release **v9.7.0** under **RBirdwatcher**.

All 18 content modules, the workspace and the release-listed test suite use `v9.7.0`. Dependency versions, source tags and exact commit locks are updated together.

This release restores the recorded FINREP input hierarchy amendment in `freebird.eil67.reference-definition-extensions.shared`: one hierarchy, 15 nodes, and the corrected `TYP_INSTRMNT_114` to `TYP_INSTRMNT_1022` relationship. `TYP_INSTRMNT_147` resolves to 12 permitted input codes; `031`, `141` and `114` also resolve. Reverse-repurchase input mapping remains unresolved, as recorded in the original amendment. Other CSV content, including the v9.6.0 F05.01 cube-link correction, is preserved. Artefact checksums and row counts are refreshed.

Repository dependency resolution and transformation links are validated. FINREP calculations have not been executed.

Import [the complete workspace](https://github.com/RBirdwatcher/freebird.eil67.workspace.f-04-01-f-05-01/tree/v9.7.0) at tag `v9.7.0` to resolve all 18 content modules.

Historical copy records, upstream documentation and earlier tags retain their original provenance.
