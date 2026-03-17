# CV-DESER-008 submission draft

## Copy/Paste Fields

- Internal Tracking ID: `CV-DESER-008`
- Batch: `Batch 2`
- Vendor: `Unitree Robotics (HangZhou YuShu TECHNOLOGY CO., LTD.)`
- Product: `unitree_sdk2`
- Affected Version: `2.0.0 (confirmed in CMakeLists.txt:2; older versions not evaluated)`
- Affected Component: CycloneDDS discovery / SEDP parameter-list parsing.
- Problem Type: Heap amplification during discovery parameter-list parsing
- CWE: `CWE-789: Uncontrolled Memory Allocation`
- Attack Vector: Adjacent network / same DDS domain.
- Privileges Required: None
- User Interaction: None
- Scope: Unchanged
- Primary Impact: Availability: High (memory pressure and repeated discovery-path DoS).

## Description

Unitree Robotics unitree_sdk2 2.0.0 bundles a discovery parameter-list parser that accepts an attacker-controlled PID_PROPERTY_LIST count after insufficient validation and allocates storage for count * sizeof(dds_property_t). A same-DDS-domain attacker can send a comparatively small discovery packet that amplifies into roughly 24x heap allocation, causing denial of service.

## External Control Proof

- The attacker controls the count field inside a network discovery PID_PROPERTY_LIST parameter.
- The bundled shared library thirdparty/lib/x86_64/libddsc.so exposes the relevant discovery entry point as ddsi_plist_init_frommsg at offset 0x43640; the internal helper name deser_generic_r is present in the library, but source code for that helper is not shipped in the repository.
- According to the verified findings, the parser accepts count after only comparing it to remaining bytes, then allocates count * sizeof(dds_property_t), enabling approximately 24x heap amplification.

## Vulnerable Locations

- Binary-only root cause entry: thirdparty/lib/x86_64/libddsc.so, ddsi_plist_init_frommsg@0x43640.
- Internal helper name observed in the library: deser_generic_r (source not bundled in repository).

## Publication Note

- After this file is published in the public advisory repository, the URL of this page can be used as the public reference for the corresponding CVE record.
- If Unitree later publishes an acknowledgment or vendor advisory, that URL can be added as an additional public reference.

## Non-Public Supporting Artifacts

- `findings.md`
- `progress.md`
- `attack-surface.md`
- `cve_reports/CV-DESER-008.md:1`

## Notes

- The affected-version statement is intentionally conservative and only claims the repository version confirmed in this workspace.
- Where the final sink is inside a precompiled object or shared library, the symbol name and verified offset are provided because source lines are not available in the repository.
