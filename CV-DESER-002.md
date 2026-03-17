# CV-DESER-002 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-002`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Public DDS topic deserialization for byte-array fields.
- Problem Type: Uncontrolled memory allocation during deserialization
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (OOM, bad_alloc, abnormal termination).

## Description

Unitree Robotics unitree_sdk2 2.0.0 deserializes multiple public DDS sequence<uint8> fields by reading an attacker-controlled length and immediately resizing the destination vector before consuming the actual payload bytes. A same-DDS-domain attacker can publish crafted topic samples that cause excessive heap allocation and denial of service in the reader thread before user callbacks run.

## External Control Proof

- For each affected topic type, the reader first consumes an external sequence length field se_1 and then uses it directly in vector::resize(se_1).
- Examples include include/unitree/idl/go2/AudioData_.hpp:225 -> include/unitree/idl/go2/AudioData_.hpp:227, include/unitree/idl/go2/Res_.hpp:245 -> include/unitree/idl/go2/Res_.hpp:247, and include/unitree/idl/ros2/PointCloud2_.hpp:492 -> include/unitree/idl/ros2/PointCloud2_.hpp:494.
- Because allocation happens before the payload copy at lines such as include/unitree/idl/go2/AudioData_.hpp:228 and include/unitree/idl/ros2/PointCloud2_.hpp:495, a short packet can still trigger a large allocation first.

## Vulnerable Locations

- AudioData_: include/unitree/idl/go2/AudioData_.hpp:225, include/unitree/idl/go2/AudioData_.hpp:227.
- Res_: include/unitree/idl/go2/Res_.hpp:245, include/unitree/idl/go2/Res_.hpp:247.
- Go2FrontVideoData_: include/unitree/idl/go2/Go2FrontVideoData_.hpp:285, include/unitree/idl/go2/Go2FrontVideoData_.hpp:287, include/unitree/idl/go2/Go2FrontVideoData_.hpp:304, include/unitree/idl/go2/Go2FrontVideoData_.hpp:306, include/unitree/idl/go2/Go2FrontVideoData_.hpp:323, include/unitree/idl/go2/Go2FrontVideoData_.hpp:325.
- PointCloud2_ data field: include/unitree/idl/ros2/PointCloud2_.hpp:492, include/unitree/idl/ros2/PointCloud2_.hpp:494.
- OccupancyGrid_: include/unitree/idl/ros2/OccupancyGrid_.hpp:390, include/unitree/idl/ros2/OccupancyGrid_.hpp:392.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-002.md:1`
- `poc/dos_dds_public_topics_unbounded_sequence.cpp`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
