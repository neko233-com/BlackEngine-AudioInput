# BlackEngine-AudioInput — development source checkpoint

English | [中文](README-CN.md)

Pure serial synthetic PCM capture controller for BlackEngine, separate package version 0.1.0.
No microphone enumeration/activation, permission prompts, callbacks or networking. MediaDevices
MockDeviceRegistry is explicit mock authority only, not OS authorization.

Initial negotiated scope: PCM16 little-endian, 48 kHz, mono, exact caller frames per block.
Matches the existing BlackEngine Duplex mono input boundary; the caller explicitly converts
copied bytes to signed int16-range samples for Duplex and retains voice authorization and
mixer rules. No coupling to user hardware or TeamVoice transmission.

- Open(registry, lease, format, capacityBlocks, maxRingBytes) gets a fresh owner session after exact direction/permission and format/ring bounds; inspect Ready/Error.
- Start/Pause/Stop/Close are serialized owner-generation lifecycle operations. Pause/stop/close wipe queued PCM and disable routes. Revocation checked before each effect; next same-owner operation clears retired session's private ring. Foreign owner calls reject without modifying controller or caller destination. Ready is cached local status, not current OS permission. Owner namespace IDs must be unique in a mock.
- Offer(registry, AudioBlock) checks exact format/byte count, strictly increasing timestamp and positive increasing sequence, and shared registry acceptance cursor. Time is supplied by caller, not capture clock. Ring full drops oldest whole block and counts each pending route lost.
- SetMonitor/SetSend default false; only live Started session can opt in. Enabling never includes older blocks, disabling jumps only that route to the current tail and reclaims blocks no enabled route still needs. Capture is independent explicit local consumer. No implicit monitor/relay.
- ReadInto(registry, route, preallocatedBytes): 1 exact copied block, 0 no route block, -1 invalid/denied. Only 1 writes destination and updates LastReadTimestamp/Sequence. Read does not consume other route claims. Caller owns previous output and must honor status. Once copied, controller cannot revoke caller copies.
- Fixed 1–256 blocks and caller byte cap prechecked; ring and timestamp/sequence arrays preallocated. Independent monotonic route cursors index the next slot directly; no hot-path scan, list shifting, or per-route PCM copy at admission. No explicit hot-path allocation in source; actual runtime allocation/real-time proof pending. No lock-free/thread-safe claim; calls must be owner-serialized.

Public development source/test checkpoint. Exact MediaDevices dependency is pinned in
wang.lock at b6382d4ef02edff874bf79375434615fb938dcb7. No module release tag. Real OS typed CWANG=0 providers require independent consent/OS
validation. Future adapter must integrate Duplex consent and TeamVoice authenticated grants
as separate downstream authority, not treat a monitor/send bit as transport authorization.

Readiness/counter/consent getters are local controller snapshots, not a live authority
check. Every effect independently checks the owner registry. The controller policy
requires strictly increasing timestamps (shared registry allows nondecreasing).
The checked-in v3 dependency pin is authored from the exact public source/schema;
materialize it without update and verify lock bytes unchanged on qualification.
The exact source checkpoint now has a scoped [official Mac ARM64 qualification](docs/Official1011.md): strict ownership passed and Source/WBC/native each passed 5/5 tests (15 executions). Other targets, benchmark and physical devices remain unqualified.

Performance checkpoint: direct O(1) queue metadata push/read after Open; copying/wiping
remains linear in negotiated block bytes. Read advances one cursor, so it reclaims at most
one block. Route-disable/pause/stop/close are bounded control-time wipes. HighWaterBlocks,
CapacityBlocks and RingBytes report logical queue occupancy/storage only, not process heap.
See [performance and provider acceptance](docs/Performance.md) for 2048-block deterministic stress tests and monotonic batch benchmark source. Actual allocator/latency and benchmark measurements remain pending.

MediaDevices now exposes seven readonly descriptor/payload classes, not exported
wide/reference value structs. This controller reconstructs its own exact session/device
and format descriptors; Offer checks and copies caller-owned bytes, never retains the
borrowed AudioBlock. Exact latest Wang 1.0.11 qualification required; no older language
compatibility path.

Required toolchain: adjacent wang-toolchain.toml (Wang 1.0.11/v1.0.11).
Externally enforced hosted qualification metadata; no current native compiler-manifest
enforcement claim and no prefilled unverified release checksum.
