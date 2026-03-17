# Security Advisories for `unitree_sdk2`

This repository publishes public security advisory drafts for multiple vulnerabilities identified in `unitree_sdk2`.

The purpose of this repository is to provide stable, public, vulnerability-specific reference pages that can be cited in CVE records and related coordinated disclosure workflows.

## Vendor / Product Information

- Vendor: Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)
- Product: `unitree_sdk2`
- Confirmed affected version in the analyzed repository snapshot: `2.0.0`

Unless otherwise stated in an individual advisory, affected-version statements in this repository are intentionally conservative and are limited to versions that were directly confirmed during analysis.

## Repository Scope

This repository contains one Markdown advisory per vulnerability.

Each advisory is intended to function as a standalone public reference and typically includes:

- a concise vulnerability summary
- affected component information
- a CVE-style technical description
- evidence that the vulnerable input is externally controllable
- vulnerable source file / line references where source code is available
- symbol / offset information where the final vulnerable behavior was verified in precompiled static objects or shared libraries

These advisories are focused on vulnerability documentation and disclosure support. They are not intended to serve as exploit releases.

## Advisory Index

- [`CV-BOF-006.md`](./CV-BOF-006.md) — Deeply nested JSON triggers stack exhaustion in `FromJsonString(...)`
- [`CV-DESER-001.md`](./CV-DESER-001.md) — Internal RPC binary fields allow uncontrolled pre-allocation before payload read
- [`CV-DESER-002.md`](./CV-DESER-002.md) — Public DDS `sequence<uint8>` fields allocate from attacker-supplied lengths
- [`CV-DESER-003.md`](./CV-DESER-003.md) — Object and scalar sequences resize from attacker-controlled element counts
- [`CV-DESER-004.md`](./CV-DESER-004.md) — Unbounded `read_string(..., 0)` allows large attacker-controlled string allocation
- [`CV-DESER-005.md`](./CV-DESER-005.md) — Large flat JSON arrays and objects are materialized without size limits
- [`CV-DESER-006.md`](./CV-DESER-006.md) — Type-mismatched JSON triggers uncaught `AnyCast` / `AnyNumberCast` exceptions
- [`CV-AUTHBYPASS-001.md`](./CV-AUTHBYPASS-001.md) — RPC responses are matched only by `requestId` without origin validation
- [`CV-AUTHBYPASS-002.md`](./CV-AUTHBYPASS-002.md) — Lease authorization relies on reusable or predictable `leaseId` tokens
- [`CV-AUTHBYPASS-003.md`](./CV-AUTHBYPASS-003.md) — Lease validation fails open when no active lease exists or the lease expired
- [`CV-DESER-007.md`](./CV-DESER-007.md) — CycloneDDS pre-allocates raw sample buffers using the full attacker-supplied sample size
- [`CV-MEMOV-001.md`](./CV-MEMOV-001.md) — XCDR2 `D-header` length can drive out-of-bounds reads on truncated object-sequence samples
- [`CV-DESER-008.md`](./CV-DESER-008.md) — Discovery `PID_PROPERTY_LIST` count validation allows approximately 24x heap amplification

## CVE Reference Use

Each advisory page in this repository is designed to be usable as a public reference for a corresponding CVE record.

After CVE IDs are assigned, advisory pages may be updated to include the official `CVE-YYYY-NNNN` identifier in:

- the document title
- the document body
- revision notes or disclosure updates, where applicable

The direct GitHub URL of each advisory page may be used as the public reference URL for the corresponding issue.

## Technical Basis

These advisories are based on source-to-sink security analysis of packet-reachable paths in `unitree_sdk2`, with emphasis on:

- DDS / RTPS / RPC reachable attack surfaces
- externally controllable data fields
- automatic deserialization and parsing behaviors
- authorization and trust-boundary failures
- validation of binary-only paths in bundled precompiled artifacts where relevant source code is not included

Where the final vulnerable behavior exists only in a bundled precompiled object or shared library, the corresponding advisory documents the relevant object name, symbol name, and verified offset.

## Disclosure Status

At the time of publication of this repository:

- these documents are advisory drafts prepared for coordinated vulnerability disclosure and CVE tracking
- public CVE identifiers may not yet have been assigned for every issue
- vendor acknowledgment, remediation status, and patch availability may be added in later revisions if such information becomes available

## Responsible Use

This repository is published for defensive security research, coordinated disclosure, incident awareness, and vulnerability reference purposes.

It is not intended to facilitate unauthorized access, service disruption, or operational misuse.

## Contact / Attribution

If attribution, coordination notes, or additional public references need to be added later, this repository may be updated accordingly.
