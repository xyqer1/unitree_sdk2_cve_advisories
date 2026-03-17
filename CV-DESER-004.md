# CV-DESER-004 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-004`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: String deserialization paths using read_string(..., 0).
- Problem Type: Uncontrolled memory allocation during deserialization
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (OOM, bad_alloc, abnormal termination).

## Description

Unitree Robotics unitree_sdk2 2.0.0 uses read_string(..., 0) for multiple network-facing string fields, treating them as unbounded. A same-DDS-domain attacker can send valid but oversized strings that are copied into std::string during automatic deserialization, causing excessive memory allocation and denial of service before application logic executes.

## External Control Proof

- The core sink is thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:797, where read_string(S&, T&, size_t N) is defined.
- The function reads attacker-controlled string_length at thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:802, performs only a bytes-available check at thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:805, skips an upper-bound check when N==0 at thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:812, and copies via std::string::assign at thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:816.
- Network-reachable call sites include include/unitree/robot/internal/internal_idl_decl/Request_.hpp:323, include/unitree/robot/internal/internal_idl_decl/Response_.hpp:300, include/unitree/idl/ros2/String_.hpp:184, include/unitree/idl/go2/ConfigChangeStatus_.hpp:203, and include/unitree/idl/go2/ConfigChangeStatus_.hpp:211.

## Vulnerable Locations

- Sink: thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:797, thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:802, thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:805, thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:812, thirdparty/include/ddscxx/org/eclipse/cyclonedds/core/cdr/cdr_stream.hpp:816.
- Internal RPC string fields: include/unitree/robot/internal/internal_idl_decl/Request_.hpp:323 and include/unitree/robot/internal/internal_idl_decl/Response_.hpp:300.
- Public topic string fields: include/unitree/idl/ros2/String_.hpp:184, include/unitree/idl/go2/ConfigChangeStatus_.hpp:203, include/unitree/idl/go2/ConfigChangeStatus_.hpp:211.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-004.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
