# CV-DESER-005 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-005`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: JSON reply materialization into STL containers.
- Problem Type: Uncontrolled resource consumption during JSON materialization
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain, or a malicious/compromised RPC peer that can control reply data.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (OOM or abnormal termination during container growth).

## Description

Unitree Robotics unitree_sdk2 2.0.0 materializes attacker-controlled JSON arrays and objects into STL containers without limiting the number of elements or members. A same-DDS-domain attacker, or a malicious/compromised peer service able to control reply data, can return a large but shallow JSON document that causes excessive memory consumption while std::vector and std::map are populated.

## External Control Proof

- Reply JSON is network-controlled Response_.data read at include/unitree/robot/internal/internal_idl_decl/Response_.hpp:300 and then forwarded into FromJsonString(...) by public client wrappers such as include/unitree/robot/a2/sport/sport_client.hpp:154 and include/unitree/robot/g1/loco/g1_loco_client.hpp:116.
- Array materialization obtains attacker-controlled arr.size() at include/unitree/common/json/jsonize.hpp:86 and repeatedly push_back(...)s elements at include/unitree/common/json/jsonize.hpp:88 through include/unitree/common/json/jsonize.hpp:93.
- Object materialization traverses all attacker-controlled map members at include/unitree/common/json/jsonize.hpp:148 through include/unitree/common/json/jsonize.hpp:154 and inserts them into std::map.

## Vulnerable Locations

- JSON materialization: include/unitree/common/json/jsonize.hpp:26, include/unitree/common/json/jsonize.hpp:28, include/unitree/common/json/jsonize.hpp:29, include/unitree/common/json/jsonize.hpp:85, include/unitree/common/json/jsonize.hpp:86, include/unitree/common/json/jsonize.hpp:88, include/unitree/common/json/jsonize.hpp:93, include/unitree/common/json/jsonize.hpp:145, include/unitree/common/json/jsonize.hpp:148, include/unitree/common/json/jsonize.hpp:154.
- Representative client wrappers: include/unitree/robot/a2/sport/sport_client.hpp:154, include/unitree/robot/g1/loco/g1_loco_client.hpp:116, include/unitree/robot/h1/loco/h1_loco_client.hpp:108.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-005.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
