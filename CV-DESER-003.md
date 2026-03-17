# CV-DESER-003 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-003`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Public DDS topic deserialization for object sequences and scalar arrays.
- Problem Type: Uncontrolled memory allocation during deserialization
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (OOM and heavy default construction before read failure).

## Description

Unitree Robotics unitree_sdk2 2.0.0 deserializes multiple public DDS object sequences and scalar arrays by reading an attacker-controlled element count and immediately resizing the destination container. A same-DDS-domain attacker can send crafted samples that force large heap allocations and large numbers of default constructions before element reads fail, causing denial of service.

## External Control Proof

- The attacker controls the serialized element count se_1, which is read from the network before any per-element validation.
- The count is then used directly in resize(se_1), for example include/unitree/idl/go2/MotorStates_.hpp:246 -> include/unitree/idl/go2/MotorStates_.hpp:248 and include/unitree/idl/ros2/PointCloud2_.hpp:448 -> include/unitree/idl/ros2/PointCloud2_.hpp:450.
- Element reads only occur afterward in loops such as include/unitree/idl/go2/MotorStates_.hpp:250 and include/unitree/idl/hg/HandState_.hpp:490, so the allocation and construction costs are already incurred.

## Vulnerable Locations

- HeightMap_: include/unitree/idl/go2/HeightMap_.hpp:367, include/unitree/idl/go2/HeightMap_.hpp:369.
- MotorStates_: include/unitree/idl/go2/MotorStates_.hpp:246, include/unitree/idl/go2/MotorStates_.hpp:248, include/unitree/idl/go2/MotorStates_.hpp:250.
- PointCloud2_ fields: include/unitree/idl/ros2/PointCloud2_.hpp:448, include/unitree/idl/ros2/PointCloud2_.hpp:450, include/unitree/idl/ros2/PointCloud2_.hpp:452.
- HandState_: include/unitree/idl/hg/HandState_.hpp:486, include/unitree/idl/hg/HandState_.hpp:488, include/unitree/idl/hg/HandState_.hpp:490, include/unitree/idl/hg/HandState_.hpp:506, include/unitree/idl/hg/HandState_.hpp:508.
- MotorCmds_: include/unitree/idl/go2/MotorCmds_.hpp:235, include/unitree/idl/go2/MotorCmds_.hpp:237.
- HandCmd_: include/unitree/idl/hg/HandCmd_.hpp:260, include/unitree/idl/hg/HandCmd_.hpp:262.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-003.md:1`
- `poc/dos_dds_nonbyte_sequences.cpp`
- `poc/dos_dds_pointcloud_fields.cpp`
- `poc/dos_dds_handstate_sequences.cpp`
- `poc/dos_dds_cmd_sequences.cpp`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
