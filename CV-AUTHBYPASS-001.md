# CV-AUTHBYPASS-001 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-AUTHBYPASS-001`
- Batch: `Batch 1`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: Internal RPC response matching and future correlation.
- Problem Type: Response spoofing / insufficient authenticity verification
- CWE: `CWE-345: Insufficient Verification of Data Authenticity`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Integrity: High (forged RPC results); Availability: Low to Medium; can also enable follow-on exploits that require controlled reply data.

## Description

Unitree Robotics unitree_sdk2 2.0.0 correlates internal RPC responses to pending requests using only requestId and does not verify the response origin. A same-DDS-domain attacker can publish a forged Response_ on the predictable response topic, win the race to a pending future, and inject attacker-controlled data or binary output into the caller.

## External Control Proof

- Predictable shared topics are defined at include/unitree/robot/channel/channel_namer.hpp:10 through include/unitree/robot/channel/channel_namer.hpp:12.
- The future queue API uses only requestId as the lookup key, as shown by include/unitree/robot/future/request_future.hpp:68, include/unitree/robot/future/request_future.hpp:69, and include/unitree/robot/future/request_future.hpp:76.
- Binary analysis of lib/x86_64/libunitree_sdk2.a(client_stub.cpp.o) shows ClientStub::ResponseFunc(void const*) at offset 0x5b4 performing future lookup around 0x621 using the response identity id, with no origin authentication. Binary analysis of lib/x86_64/libunitree_sdk2.a(client_base.cpp.o) shows caller-visible data copied before status handling in ClientBase::Call(...) starting at 0x1f6. Binary analysis of lib/x86_64/libunitree_sdk2.a(server.cpp.o) shows Server::ServerRequestHandler(...) copying RequestIdentity into the response around 0x73b/0x74b, which helps an attacker target collisions.

## Vulnerable Locations

- Shared topic naming: include/unitree/robot/channel/channel_namer.hpp:10, include/unitree/robot/channel/channel_namer.hpp:11, include/unitree/robot/channel/channel_namer.hpp:12.
- Future queue keyed by requestId: include/unitree/robot/future/request_future.hpp:68, include/unitree/robot/future/request_future.hpp:69, include/unitree/robot/future/request_future.hpp:76.
- Response header structure: include/unitree/robot/internal/internal_idl_decl/RequestIdentity_.hpp:23, include/unitree/robot/internal/internal_idl_decl/RequestIdentity_.hpp:24, include/unitree/robot/internal/internal_idl_decl/ResponseHeader_.hpp:26, include/unitree/robot/internal/internal_idl_decl/ResponseHeader_.hpp:38, include/unitree/robot/internal/internal_idl_decl/ResponseHeader_.hpp:42.
- Binary-only implementation points: lib/x86_64/libunitree_sdk2.a(client_stub.cpp.o)@0x5b4 and @0x621; lib/x86_64/libunitree_sdk2.a(client_base.cpp.o)@0x1f6 and @0x3d9; lib/x86_64/libunitree_sdk2.a(server.cpp.o)@0x392, @0x73b, @0x74b.

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-AUTHBYPASS-001.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
