# v4.0.0 dependency audit

All 19 content modules and all 41 declared content dependency edges select the
literal version `v4.0.0`. Source refs select the matching Git tag. The workspace
lock records the exact commits for all 19 modules. There are **zero version
mismatches**, missing module repositories or dependency cycles.

The content audit checks 69 SM-Cubes CSVs. There are no missing variable,
maintenance-agency, domain, subdomain or member references, and no duplicate
natural or technical IDs. The ECB data and FreeBIRD supplement are included.

## Remaining content findings

- `EBA_Q&A_2014_1214` is referenced by two official legal-reference rows but is
  absent from the downloaded legal-text table.
- Five distinct cube/field pairs remain unresolved across 22 existing
  transformation-link rows. Their source and destination field codes are reversed.

| Cube | Code recorded in the link | Existing code on that cube |
| --- | --- | --- |
| Input INSTRMNT | TYP_INSTRMNT | INSTRMNT_TYP_PRDCT |
| Input CLLTRL | TYP_CLLTRL | CLLTRL_TYP |
| F.04.01 reference output | INSTRMNT_TYP_PRDCT | TYP_INSTRMNT |
| F.05.01 reference output | INSTRMNT_TYP_PRDCT | TYP_INSTRMNT |
| F.05.01 reference output | CLLTRL_TYP | TYP_CLLTRL |

These are nine instrument links in F.04.01, eight instrument links in F.05.01 and
five collateral links in F.05.01. Exchanging the two field codes resolves all 22
rows against existing cube definitions. They predate the ECB imports and are
unchanged by this release-metadata update.

Legacy/version-qualified legal OBJECT_ID annotations require separate identifier
reconciliation: raw comparison does not match 189 cube, 11 variable and two
member strings. These annotation strings are not counted as typed FK failures.

The EIL cube inventory also differs from the retained SQLDeveloper baseline.
Its historical derived_from relation does not claim that the current ECB tables
were generated from those SQLDeveloper files. The test suite retains an existing
expected-value discrepancy in its two loan-and-guarantee scenarios.

The complete JSON report lists affected rows and source snapshots. This audit
checks metadata consistency; it does not certify FINREP runtime calculations.

See [full audit data](ECB_DEPENDENCY_AUDIT.json).
