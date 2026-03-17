# CV-AUTHBYPASS-002 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-AUTHBYPASS-002`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Lease-based authorization for protected RPC handlers.
- Problem Type: Incorrect authorization using an unbound bearer token
- CWE: `CWE-863: Incorrect Authorization`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Integrity: High and Availability: High for services protected by lease checks.

## Description

Unitree Robotics unitree_sdk2 2.0.0 implements lease authorization as a bearer-token model that accepts only leaseId and does not bind the lease to the original requester. A same-DDS-domain attacker who observes a valid leaseId, or predicts a time-derived leaseId, can reuse it in RequestHeader.lease.id to invoke protected RPC handlers and renew stolen access.

## External Control Proof

- RequestHeader carries only RequestIdentity, RequestLease, and RequestPolicy, and RequestLease itself only contains id, as shown by include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:23, include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:32, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:28, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:29, and include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:47.
- LeaseServer::GenerateId(const std::string& name) is declared at include/unitree/robot/server/lease_server.hpp:46. Binary analysis of lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o) shows the implementation at offset 0x9f8 ignoring the name parameter and returning a time-related value, making prediction or correlation possible.
- Binary analysis of lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o) at offset 0x2c0 shows CheckRequestLeaseDenied(long) validating only leaseId and expiry state, with no requester binding. Server::ServerRequestHandler(...) then gates protected handlers on that boolean result.

## Vulnerable Locations

- Lease API declarations: include/unitree/robot/server/server.hpp:34, include/unitree/robot/server/server.hpp:47, include/unitree/robot/server/server.hpp:48, include/unitree/robot/server/server.hpp:55, include/unitree/robot/server/lease_server.hpp:38, include/unitree/robot/server/lease_server.hpp:44, include/unitree/robot/server/lease_server.hpp:46.
- Bearer-token request structure: include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:23, include/unitree/robot/internal/internal_idl_decl/RequestLease_.hpp:32, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:28, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:29, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:47, include/unitree/robot/internal/internal_idl_decl/RequestHeader_.hpp:48.
- Binary-only implementation points: lib/x86_64/libunitree_sdk2.a(lease_server.cpp.o)@0x9f8 and @0x2c0.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-AUTHBYPASS-002.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
