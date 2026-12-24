# v0.9.3 — coordinated FINREP module and test-suite release (2026-11-22)

Publish the workspace, all 18 transitive modules and FINREP test suite at `v0.9.3`, with matching versions, tags, dependency pins and report-package metadata. Includes the published F04.01 repair (113 cube links; all 125 item-link parent references resolve). Preserves baseline content and fixtures, previous tags and historical provenance.

# v0.9.2 — coordinated module release (2026-11-21)

Based on v0.9.1, default-branch commit `c9c0fb0341082190e08b082beede55eff005ec8e`. Module versions, tags, dependencies, exact source pins and workspace locks use `v0.9.2`. Content bytes are preserved except report-package version metadata; registered hashes and row counts are refreshed. Existing tags, historical provenance and separately versioned software/test-suite pins are unchanged.

# FreeBIRDHub v0.9.1

This repository is part of the [FINREP workspace](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/tree/v0.9.1) release. Use tag `v0.9.1`. Content is copied from `https://github.com/RBirdwatcher/freebird.eil67.reference-definitions.shared` at `43e999cf7b8f4fd36384d56f3af31cfa0cec67c7` on `feat/match_ecb_file_headers` (content version `v9.7.0-ecb68.1`). All selected content dependencies use FreeBIRDHub v0.9.1 tags and exact commit pins. BIRD 6.8 CSVs, calculation code and fixtures retain their source bytes. See `FREEBIRDHUB_V0_9_1_COPY.json` for provenance.

## Source release history

# v9.7.0

Coordinated release of 18 content modules, workspace and test suite. Restores the November 14 FINREP input hierarchy amendment in the shared reference-extension module: one new hierarchy with 15 nodes and the corrected 114 to 1022 relationship. 147 resolves to 12 permitted input codes; 031, 141 and 114 also resolve. The recorded unresolved reverse-repurchase mapping remains explicit. Other CSV bytes are preserved. Module versions, recursive dependency manifests, workspace locks, report-package versions, artefact checksums and row counts are synchronized. FINREP calculations have not been executed.

# v9.6.0

Coordinated release of 18 content modules, workspace and test suite. Includes the F05.01 cube-link correction from `75c69ffacbddf094341d5d0c10f1eddc08691d6b`: 404 links, zero unlinked executable rules and zero item links with missing parents. All selected CSV bytes are preserved. Module versions, recursive dependency manifests, workspace locks, report-package versions, artefact checksums and row counts are synchronized. FINREP calculations have not been executed.

# v9.5.0 — release the latest report output and transformation content

All 18 content modules, the workspace and the selected test suite use `v9.5.0`. Dependency versions, source tags and exact commit locks are updated together.

This release includes the latest user-authored F 04.01 and F 05.01 reference-output and transformation content: 1,838 data rows across 12 CSVs in four repositories. Artefact checksums and row counts are refreshed.

The two `logical_transformation_rule.csv` headers are corrected to the nine-column layout used by BirdBench ExporterJoins. Every byte after those header lines is preserved. All other CSVs are preserved exactly from the selected main commits.

Repository dependency resolution is validated; FINREP calculations have not been executed. The supplied F 05.01 transformation content contains 371 item-link rows whose parent cube-link IDs are absent from the selected content. These rows are retained and detailed in the content audit.

# v9.0.0 — release the latest user-authored FINREP join configuration

All 18 content modules, the workspace and the selected test suite use `v9.0.0`. Dependency versions, source tags and exact commit locks are updated together.

This release includes both join CSV updates from configuration commit `0cc041677f76a8f7d23e3d4ed1fa21a827e49b81`. `join_for_product_il_definitions_FINREP_REF.csv` now contains 16 rows, and `join_for_product_to_reference_category_FINREP_REF.csv` contains 34 rows. Both files are preserved byte for byte from that commit, with registered checksums and row counts refreshed. All other CSV content is unchanged from v8.0.0.

Both report reference-output modules and transformation modules contain header-only schemas. Repository dependency resolution is validated; FINREP calculations have not been executed for this release.

# v8.0.0 — release the latest user-authored FINREP join configuration

All 18 content modules, the workspace and the selected test suite use `v8.0.0`. Dependency versions, source tags and exact commit locks are updated together.

This release includes the user-authored change to `configuration.finrep/artefacts/joins_configuration/join_for_product_to_reference_category_FINREP_REF.csv` from configuration commit `6bb93293cbf2a97d8b073ed3f497cb273088161e`. The CSV is preserved byte for byte from that commit, with its registered checksum and row counts refreshed. All other CSV content is unchanged from v7.0.0.

Both report reference-output modules and transformation modules contain header-only schemas. Repository dependency resolution is validated; FINREP calculations have not been executed for this release.

# v7.0.0 — update F04 output schemas, mappings and FINREP conditions

All 18 content modules, the workspace and the selected test suite use `v7.0.0`. Dependency versions, source tags and exact commit locks are updated together.

The F 04.01 reference-output `cube.csv` and `cube_structure_item.csv` retain their original headers, removing 20 cube rows and 75 structure-item rows. The F 04.01 semantic mapping file contains the nine exported rows for `M_F_04_01_REF_FINREP 3_3_0`.

In `join_for_product_to_reference_category_FINREP_REF.csv`, all 66 instances of `TYP_INSTRMNT=` are replaced with `INSTRMNT_TYP_PRDCT=`; its 185 data rows are retained.

No retained SM-Cubes CSV cell exactly references a removed output identifier. The 22 combined F04/F05 mapping assignment IDs are unique and their mapping definitions resolve.

Both report reference-output modules and transformation modules contain header-only schemas. Repository dependency resolution is validated; FINREP calculations have not been executed for this release.

# v6.0.0 — clear report transformation data

All 18 content modules, the workspace and the selected test suite use `v6.0.0`. Dependency versions, source tags and exact commit locks are updated together.

The `cube_link.csv`, `cube_structure_item_link.csv`, `logical_transformation_rule.csv` and `routine.csv` files in both report transformation modules retain only their original headers. This removes 1,731 data rows across eight files.

Clearing the F 05.01 transformation links removes the missing output-definition references recorded for those links in v5.0.0. No retained SM-Cubes CSV contains an exact reference to a removed transformation identifier.

Both report transformation modules intentionally contain header-only CSVs. Repository dependency resolution is validated; report calculations have not been executed with the cleared transformation definitions.

# v5.0.0 — semantic mappings and F 05.01 output reset

All 18 content modules, the workspace and the selected test suite use `v5.0.0`. Dependency versions, source tags and exact commit locks are updated together. Earlier tags are preserved.

The F 05.01 reference-output CSVs retain only their headers. Six shared semantic-integration CSVs are replaced from `database_export(14)/smcubes_artefacts`; the F 05.01 assignment CSV contains only the 13 rows whose `CUBE_MAPPING_ID` is `M_F_05_01_REF_FINREP 3_3_0`. Shared mapping changes also apply to F 04.01.

F 05.01 output definitions are intentionally empty. Existing F 05.01 transformation links still reference the removed cubes and structure items. Repository dependency resolution is validated; report calculations have not been run for this changed content.

# Release v4.0.0

Coordinated release of all 21 FreeBIRDHub repositories. Active release versions,
content dependency versions and Git tag refs use the exact string `v4.0.0`.
The workspace lock is regenerated with the exact commits for all 19 content
modules, and each child manifest pins its immediate dependency commits.

The existing CSV/Python data, routines and test fixtures are preserved. Both
report-package JSON descriptors now record release/dependency versions; their
artefact checksums are updated. SM-Cubes remains 2.0 and manifest schema versions
are unchanged. Historical provenance and separately hosted runtime software
requirements retain their original identities and pins.

See the [workspace release notes](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/blob/v4.0.0/RELEASE_NOTES.md) for validation and existing
content findings. This release aligns metadata; runtime calculations are not certified.

# Prerelease 3.0.0-ecb.2

Adds the requested 118 synthetic variables and restores ECB, ECB6 and USER
agencies. Uses USER and the official STRNG domain for the synthetic variables.
All official rows and all other CSV files remain unchanged.

The refreshed [dependency audit](ECB_DEPENDENCY_AUDIT.md) confirms these reference
gaps are closed and explains the existing reversed source/destination codes in
22 transformation rows. Other consumer pins and the workspace lock are unchanged.
Existing release tags are preserved. SM-Cubes remains 2.0.

# Prerelease 3.0.0-ecb.1

Imports 11,475 official rows in 12 matching tables from the owner's ECB BIRD
download. Preserves the current CSV headers, generates missing technical IDs
without collisions and retains files with no official counterpart. Updates
manifest versions, row counts, checksums and source provenance.

The dataset changes incompatibly with the existing FreeBIRD-specific reference
content, so this is a new major prerelease. SM-Cubes remains 2.0. See the
[dependency audit](ECB_DEPENDENCY_AUDIT.md) for missing references and unchanged
consumer pins. The extension module pins the new reference-definition release;
other modules and the workspace lock are unchanged.

# Release 2.0.0

This is a coordinated major release of the simplified 19-module workspace.

Metadata fields and dependency contracts changed incompatibly from 1.2.0. Modules
whose payload did not change also advance to 2.0.0 so all dependency pins select
the same tested workspace. Historical tags are preserved.

See the [workspace release notes](https://github.com/regcommunity/freebird.eil67.workspace.f-04-01-f-05-01/blob/v2.0.0/RELEASE_NOTES.md)
for changes, runtime compatibility, verification, and retired repositories.
