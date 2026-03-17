# CV-MEMOV-001 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-MEMOV-001`
- Batch: `Batch 2`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: CycloneDDS XCDR2 parser used by public object-sequence topics.
- Problem Type: Out-of-bounds read during XCDR2 parsing
- CWE: `CWE-125: Out-of-bounds Read`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (crash); confidentiality impact not claimed.

## Description

Unitree Robotics unitree_sdk2 2.0.0 bundles an XCDR2 parser that trusts an attacker-controlled D-header length when establishing nested object bounds. A same-DDS-domain attacker can send a truncated object-sequence sample with an inflated D-header length, causing subsequent element reads to move beyond the real buffer and crash the process.

## External Control Proof

- The attacker controls the XCDR2 D-header length field inside the network sample. Public reader entry points include include/unitree/idl/go2/MotorStates_.hpp:242, include/unitree/idl/hg/HandState_.hpp:482, and include/unitree/idl/ros2/PointCloud2_.hpp:444.
- The root cause is in the bundled shared library thirdparty/lib/x86_64/libddscxx.so: xcdr_v2_stream::read_d_header() at offset 0x1590a6 uses the attacker-controlled length to derive a delimiter, and cdr_stream::bytes_available() at offset 0x15268e subsequently compares against that delimiter instead of the real sample end.
- Because the parser state is corrupted before per-element reads, the out-of-bounds access occurs before any application-level validation can intervene.

## Vulnerable Locations

- Representative source-level read paths: include/unitree/idl/go2/MotorStates_.hpp:242, include/unitree/idl/go2/MotorStates_.hpp:246, include/unitree/idl/go2/MotorStates_.hpp:248, include/unitree/idl/go2/MotorStates_.hpp:250; include/unitree/idl/hg/HandState_.hpp:482, include/unitree/idl/hg/HandState_.hpp:486, include/unitree/idl/hg/HandState_.hpp:488, include/unitree/idl/hg/HandState_.hpp:490; include/unitree/idl/ros2/PointCloud2_.hpp:444, include/unitree/idl/ros2/PointCloud2_.hpp:448, include/unitree/idl/ros2/PointCloud2_.hpp:450, include/unitree/idl/ros2/PointCloud2_.hpp:452.
- Binary-only root cause: thirdparty/lib/x86_64/libddscxx.so, xcdr_v2_stream::read_d_header()@0x1590a6 and cdr_stream::bytes_available()@0x15268e.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-MEMOV-001.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
