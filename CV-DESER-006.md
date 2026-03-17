# CV-DESER-006 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-006`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Typed JSON conversion and getter wrappers.
- Problem Type: Denial of service via uncaught exception
- CWE: `CWE-248: Uncaught Exception`
- Attack Vector: Adjacent network / same DDS domain, or a malicious/compromised RPC peer that can control reply data.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (process termination with small malformed input).

## Description

Unitree Robotics unitree_sdk2 2.0.0 converts attacker-controlled JSON into typed objects without catching AnyCast and AnyNumberCast exceptions. A same-DDS-domain attacker, or a malicious/compromised peer service able to control reply data, can send type-mismatched JSON that causes BadCastException to escape and terminate the process.

## External Control Proof

- Reply JSON is network-controlled Response_.data read at include/unitree/robot/internal/internal_idl_decl/Response_.hpp:300 and passed into FromJsonString(...) by public wrappers such as include/unitree/robot/g1/loco/g1_loco_client.hpp:46 and include/unitree/robot/a2/sport/sport_client.hpp:154.
- Typed field getters in include/unitree/common/json/json_config.hpp directly call AnyCast and AnyNumberCast at include/unitree/common/json/json_config.hpp:33, include/unitree/common/json/json_config.hpp:40, include/unitree/common/json/json_config.hpp:85, and include/unitree/common/json/json_config.hpp:92.
- Type mismatch exceptions are raised at include/unitree/common/any.hpp:277, include/unitree/common/any.hpp:345, and include/unitree/common/any.hpp:349, and the wrapper call paths do not isolate them with try/catch.

## Vulnerable Locations

- Exception sinks: include/unitree/common/any.hpp:277, include/unitree/common/any.hpp:345, include/unitree/common/any.hpp:349.
- Type-conversion helpers: include/unitree/common/json/json_config.hpp:33, include/unitree/common/json/json_config.hpp:40, include/unitree/common/json/json_config.hpp:55, include/unitree/common/json/json_config.hpp:71, include/unitree/common/json/json_config.hpp:85, include/unitree/common/json/json_config.hpp:92, include/unitree/common/json/json_config.hpp:107, include/unitree/common/json/json_config.hpp:123.
- Representative wrapper entry points: include/unitree/robot/g1/loco/g1_loco_client.hpp:46, include/unitree/robot/h1/loco/h1_loco_client.hpp:48, include/unitree/robot/a2/sport/sport_client.hpp:154.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-006.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
