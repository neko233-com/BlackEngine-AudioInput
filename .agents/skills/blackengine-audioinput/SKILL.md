---
name: blackengine-audioinput
description: "Use bounded synthetic 48k PCM16 mono capture, independent consent routes and owner lifecycle."
---
# BlackEngine-AudioInput
- Package version 0.1.0, src/AudioInput.wang, dependency MediaDevices exact public commit 24c23a4da590147d5b7b30aed601d0f12dae8fc9 in v3 lock.
- Open explicit lease/format/cap; Start only current owner; Offer exact validated AudioBlock.
- CaptureRoute, MonitorRoute, SendRoute; no automatic monitor/transmit, flags default false, never retroactive.
- ReadInto exact caller-owned preallocated bytes; only code1 is a valid block. Do not use a previous buffer on 0/-1. Inspect timestamp/sequence only after success.
- Check overrun and per-route dropped counters; pause/stop/close/revoke clears pending local data.
- Synthetic tests/AudioInput.test.wang strict; free public hosted after qualified compiler and exact dependency. CWANG=0, no microphone permission/device/native RT/network claim.
- Duplex adapter explicitly converts mono little-endian PCM16; TeamVoice independently authenticates send grants.

Current development source checkpoint, not actual compiler/VM/native qualification. Materialize the exact lock without update, verify lock bytes unchanged, and treat local state getters as snapshots rather than permission.
