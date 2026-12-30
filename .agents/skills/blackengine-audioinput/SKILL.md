---
name: blackengine-audioinput
description: "Plan and qualify BlackEngine bounded audio input and consent lifecycle."
---
# BlackEngine-AudioInput
Documentation-only repository at this phase; do not guess executable API.
- Planned pure controller: 48k mono PCM16LE, exact owner and generation, bounded ring, monotonic sequence/time, independent local capture / monitor / send; both monitor/send default false.
- Real OS permission/device access is separate. No raw Ptr, implicit capture or automatic send. All ordinary tests synthetic only.
- Wait for exact public MediaDevices pin and qualified official Wang; use CWANG=0 and affected strict tests on free standard public hosted runner. No routine local builds.
- Update this skill with actual public signatures, failure contracts, tests and receipts only after source is verified. No production tag or device support claim now.
