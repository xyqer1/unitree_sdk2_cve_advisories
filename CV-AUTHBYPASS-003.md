# CV-AUTHBYPASS-003 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-AUTHBYPASS-003`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Lease validation path used before protected RPC handler invocation.
- Problem Type: Authorization bypass caused by fail-open validation
- CWE: `CWE-636: Not Failing Securely (Failing Open)`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Integrity: High and Availability: High for handlers that rely on lease checks.

## Description

Unitree Robotics unitree_sdk2 2.0.0 fails open when lease validation runs with no active lease or with an expired lease. A same-DDS-domain attacker can send a normal Request_ with a crafted lease.id, including zero during cold start, and reach handlers that were intended to require an active lease.

## External Control Proof

- The attacker controls RequestHeader.lease.id through the network request structure at include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:23 and include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:29 / include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:47.
- Binary analysis of lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o) shows CheckRequestLeaseDenied(long) at offset 0x2c0 taking an allow path for an empty-cache condition at 0x30f -> 0x31e and another allow path for expired-state handling at 0x34f -> 0x365.
- Binary analysis of lib/x86_64/libunitree_sdk2.a(server.cpp.o) shows Server::ServerRequestHandler(...) using only that boolean result before invoking the real handler, so the fail-open decision is directly reachable from network input.

## Vulnerable Locations

- Lease validation declarations: include/unitree/robot/server/server.hpp:55 and include/unitree/robot/server/lease_server.hpp:38.
- Attacker-controlled request field: include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:23, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:29, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:47, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:48.
- Binary-only implementation points: lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o)@0x2c0, @0x30f, @0x31e, @0x34f, @0x365; lib/x86_64/libunitree_sdk2.a(server.cpp.o)@0x392.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-AUTHBYPASS-003.md:1`
- `poc/auth_lease_failopen.cpp`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
