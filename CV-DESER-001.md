# CV-DESER-001 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-001`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Internal RPC Request_ / Response_ binary field deserialization.
- Problem Type: Uncontrolled memory allocation during deserialization
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (OOM, bad_alloc, abnormal termination).

## Description

Unitree Robotics unitree_sdk2 2.0.0 allocates memory for internal RPC binary fields using an attacker-controlled length before reading the actual payload bytes. A same-DDS-domain attacker can send a crafted Request_ or Response_ sample with a large sequence length and trigger excessive heap allocation, leading to bad_alloc or process termination before the application processes the message.

## External Control Proof

- The attacker controls the serialized sequence length field read into se_1 at include/unitree/robot/internal/internal_idl_decl/Request_.hpp:335 and include/unitree/robot/internal/internal_idl_decl/Response_.hpp:312.
- The generated code immediately resizes the destination vector using that attacker-controlled value at include/unitree/robot/internal/internal_idl_decl/Request_.hpp:337 and include/unitree/robot/internal/internal_idl_decl/Response_.hpp:314.
- Only after allocation does the code attempt to read payload bytes at include/unitree/robot/internal/internal_idl_decl/Request_.hpp:339 and include/unitree/robot/internal/internal_idl_decl/Response_.hpp:316.

## Vulnerable Locations

- Request_ binary path: include/unitree/robot/internal/internal_idl_decl/Request_.hpp:335, include/unitree/robot/internal/internal_idl_decl/Request_.hpp:337, include/unitree/robot/internal/internal_idl_decl/Request_.hpp:339.
- Response_ binary path: include/unitree/robot/internal/internal_idl_decl/Response_.hpp:312, include/unitree/robot/internal/internal_idl_decl/Response_.hpp:314, include/unitree/robot/internal/internal_idl_decl/Response_.hpp:316.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-001.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
