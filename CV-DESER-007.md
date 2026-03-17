# CV-DESER-007 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-007`
- Batch: `Batch 2`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: CycloneDDS serdata creation for inbound fragmented samples.
- Problem Type: Uncontrolled memory allocation before type parsing
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (large heap allocations in middleware before application parsing).

## Description

Unitree Robotics unitree_sdk2 2.0.0 bundles CycloneDDS code that allocates a raw sample buffer using the full attacker-supplied serialized sample size before type-specific parsing occurs. A same-DDS-domain attacker can send a very large fragmented RTPS sample and force the middleware to allocate a correspondingly large buffer even for fixed-size topic types, causing denial of service.

## External Control Proof

- The network-controlled serialized sample size is part of the fragchain/iov processing contract documented at thirdparty/include/dds/ddsi/ddsi_serdata.h:81 and thirdparty/include/dds/ddsi/ddsi_serdata.h:83.
- serdata_from_ser(...) and serdata_from_ser_iov(...) call d->resize(size) before any type parsing at thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:385, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:386, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:412, and thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:413.
- The actual raw allocation occurs in ddscxx_serdata<T>::resize(size_t) at thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:727 and thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:738, where requested_size directly feeds new[].

## Vulnerable Locations

- Size semantics: thirdparty/include/dds/ddsi/ddsi_serdata.h:81, thirdparty/include/dds/ddsi/ddsi_serdata.h:83.
- Pre-allocation before parsing: thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:385, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:386, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:412, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:413, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:421.
- Allocation sink: thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:727, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:738, thirdparty/include/ddscxx/org/eclipse/cyclonedds/topic/datatopic.hpp:739.
- Reader construction path: include/unitree/common/dds/dds_entity.hpp:370, include/unitree/common/dds/dds_entity.hpp:371, include/unitree/common/dds/dds_entity.hpp:373; fixed-size topic example: include/unitree/idl/ros2/Time_.hpp:186 and include/unitree/idl/ros2/Time_.hpp:216.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-007.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
