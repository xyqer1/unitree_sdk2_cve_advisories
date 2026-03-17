# CV-BOF-006 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-BOF-006`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: JSON reply parsing and lease request parsing pipeline.
- Problem Type: Denial of service via uncontrolled recursion
- CWE: `CWE-674: Uncontrolled Recursion`
- Attack Vector: Adjacent network / same DDS domain, or a malicious/compromised RPC peer that can control reply data.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (process crash via stack exhaustion).

## Description

Unitree Robotics unitree_sdk2 2.0.0 does not enforce a nesting-depth limit when parsing attacker-controlled JSON in RPC replies and lease requests. An attacker on the same DDS domain, or a malicious/compromised peer service able to control reply data, can send deeply nested JSON that reaches FromJsonString(...) and recursively descends until the process crashes because of stack exhaustion.

## External Control Proof

- Attacker-controlled reply data is deserialized into Response_.data at include/unitree/robot/internal/internal_idl_decl/Response_.hpp:300 and is then passed by multiple public client wrappers directly into FromJsonString(...), for example include/unitree/robot/g1/loco/g1_loco_client.hpp:46, include/unitree/robot/h1/loco/h1_loco_client.hpp:48, include/unitree/robot/a2/sport/sport_client.hpp:154, include/unitree/robot/g1/audio/g1_audio_client.hpp:50, and include/unitree/robot/a2/audio/audio_client.hpp:50.
- Lease-request JSON is attacker-controlled Request_.parameter data read at include/unitree/robot/internal/internal_idl_decl/Request_.hpp:323 and then forwarded into the precompiled LeaseServer::Apply(...) implementation.
- The parser entry is include/unitree/common/json/jsonize.hpp:26, include/unitree/common/json/jsonize.hpp:28, and include/unitree/common/json/jsonize.hpp:29. Recursive descent continues through include/unitree/common/json/jsonize.hpp:92 and include/unitree/common/json/jsonize.hpp:153, so recursion depth is directly controlled by attacker-supplied nesting depth.

## Vulnerable Locations

- Parser entry and recursion: include/unitree/common/json/jsonize.hpp:26, include/unitree/common/json/jsonize.hpp:28, include/unitree/common/json/jsonize.hpp:29, include/unitree/common/json/jsonize.hpp:85, include/unitree/common/json/jsonize.hpp:92, include/unitree/common/json/jsonize.hpp:145, include/unitree/common/json/jsonize.hpp:153.
- Representative reply call sites: include/unitree/robot/g1/loco/g1_loco_client.hpp:46, include/unitree/robot/g1/loco/g1_loco_client.hpp:60, include/unitree/robot/h1/loco/h1_loco_client.hpp:48, include/unitree/robot/h1/loco/h1_loco_client.hpp:60, include/unitree/robot/a2/sport/sport_client.hpp:154.
- Lease path: include/unitree/robot/internal/internal_idl_decl/Request_.hpp:323; binary-only sink in lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o), symbol unitree::robot::LeaseServer::Apply(...), call to FromJsonString<ApplyLeaseParameter> at offset 0x657.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-BOF-006.md:1`
- `poc/dos_json_deep_nesting.cpp`
- `poc/dos_json_config_parse.cpp`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
