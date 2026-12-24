# freebird.eil67.reference-definitions.shared

Release **v4.0.0**; SM-Cubes standard **2.0**.

Reference and shared definition rows from the flat SM Cubes export.

## Import

Import `https://github.com/FreeBIRDHub/freebird.eil67.reference-definitions.shared` at tag `v4.0.0`.
The release version, dependency-version records and source tag refs all use
the exact string `v4.0.0`, including the leading `v`. Child manifest entries
also pin dependency commits. All artefact paths are relative to this repository.

[Complete workspace](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/tree/v4.0.0) · [Release notes](RELEASE_NOTES.md)

## Dependencies

This module has no declared content-module dependencies.

## Content and validation

Contains the official ECB reference tables plus the FreeBIRD supplement:
1,946 variables (including 118 USER/STRNG synthetic variables) and four
maintenance agencies: BIRD, ECB, ECB6 and USER. The two variable-set CSVs
are retained because the ECB download contains no counterparts.

This release aligns metadata and dependencies. CSV/Python content is unchanged
from the preceding repository head. Report-package descriptors, where present,
now also record the release and their dependency versions explicitly.
See the [workspace release notes](https://github.com/FreeBIRDHub/freebird.eil67.workspace.f-04-01-f-05-01/blob/v4.0.0/RELEASE_NOTES.md) for validation and existing
content findings; metadata alignment does not certify runtime calculations.

## Provenance

Historical extraction, ECB import, FreeBIRD supplement and copy records are
retained in module.json and FREEBIRDHUB_COPY.json where applicable. Their
original versions and commits describe provenance, not active release pins.
Existing Git tags are preserved.
