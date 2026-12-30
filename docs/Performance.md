# AudioInput performance and future provider acceptance

Scope: exact official Mac ARM64 Source/WBC/native functional tests each 5/5 pass (including deterministic stress), see [qualification](Official1011.md). Benchmark is still unexecuted; no microphone, speaker, device clock, measured performance or RT claim.

## Queue invariants and work bounds
One PCM slab, sequence/timestamp arrays, absolute first/next positions,
capture cursor plus optional monitor/send cursors. Invariant first <= each active
cursor <= next, next-first <= capacity. Slot is logical position modulo fixed capacity.
- Push: one owner validation and exact block copy, at most one whole oldest eviction
  if full, one count per route at evicted position, no search or queue shift.
- Read: direct route cursor, one block copy, increment one cursor. Oldest retained
  position is minimum active cursor, so a read can retire/wipe at most one block.
  Enabling an inactive route starts at next (never replay); disabling advances it
  to next and may reclaim up to capacity blocks, explicitly bounded control-time.
- All cursor calculations use int64; next==max refuses before shared owner
  acceptance. Stop/start/close/revoke wipe and reset physical logical positions;
  shared offered sequence/time persists through stop within same session.
- Logical RingBytes = capacity × block bytes (fixed at Open), HighWaterBlocks is
  lifetime logical maximum, BufferedBlocks retained count. No process-memory inference.
- Block byte transfer/zeroing O(block bytes), queue metadata O(1) per normal
  operation. No source-level allocations of new rings/metadata during Offer/ReadInto.
  Actual runtime allocations/hidden host slots need measured evidence.

Stress source: 2048 offered tiny 2-frame blocks, capacity4 (16 B PCM), expected
1024 whole-block overruns and loss of 1024 per deliberately lagging route, 4-block
high-water; read every retained exact PCM sequence separately per route. A second
slow-route case proves fast capture is not delayed, only lagging monitor loses data,
and disabling it reclaims held samples without re-enable replay.

## Reproducible hosted microbenchmark
After official 1.0.11 qualification, materialize exact locked public MediaDevices
without update and compare wang.lock bytes before/after. Use free standard public
native ARM64 runner, CWANG=0, exact compiler SHA/OS/ISA/backend, no user hardware.
Copy this package to isolated runner workspace and change only copy's entry to
bench/AudioInputBench.wang or bench/AudioOutputBench.wang respectively. Strict
ownership check first; run source and affected WBC/native where supported.
No routine local test or benchmark; no full-engine sweep.

480 frames @48k = exact 10ms nominal quantum. Each capacity4/256 cohort preallocates
PCM and output and 64 timing slots, warms 32 blocks, then times 64 batches of 32 blocks
(2048 blocks). Synthetic timestamps are logical sequence ×10,000,000 ns, not a hardware
clock. Time.NowUs is a process/VM monotonic host clock in current non-Wasm implementation.
Nearest-rank p50/95/99 indexes31/60/63 for 64 *batch* samples; report actual microseconds
per batch, input four operations per block, output two, and total timed frame/PCM work.
Setup, sorting, reporting outside timing; timed region includes mock registry calls,
block construction and asserts, so not isolated callback service time. Never divide a
batch percentile and label it p99 individual callback latency. Same machine/compiler/
mode/fixture; capacities are comparable only when those identities match.
No fabricated thresholds or performance values; report actual raw elapsed and counts.

## Future native provider acceptance (post-release, optional CWANG=0)
Typed root/device generation/session permission, OS format negotiated explicitly, no
raw Ptr or old WinMM bridge. Windows WASAPI shared event-driven; Apple Core Audio
AUHAL, actual privacy authorization. Provider-owned preallocated SPSC ring independent
of this serial controller. A producer must not move consumer cursor without proof;
native drop-oldest needs verified sequence ownership, otherwise choose drop-newest.
No VM callback, heap allocation, blocking lock, logging/device enumeration or network
send in real-time callback. Stop/cancel/close invalidates admission, signals owner,
unregisters callbacks and awaits in-flight acknowledgement before wiping/freeing;
unknown timeout remains explicit closing/quarantine. No device auto activation.

Qualification steps:
1. Synthetic provider fake event and variable packet sizes with explicit negotiated
   format, no permission/no device, stale/foreign/root/wrong direction, malformed
   window, underrun/overrun, cancellation/revoke/drain and no live resource growth.
2. Instrument allocator counts/bytes after warmup, including hidden host cells; assert
   zero callback allocations and bounded live slots on exact admitted callback path.
   Explicitly measure controller/source overhead separately; source absence of Bytes.New
   does not establish zero allocator traffic. Record ring bytes, committed/resident
   memory high-water, host cell counts, callback work and CPU.
3. Real-time performance on explicitly approved physical endpoint only, not free hosted
   fake endpoints or routine user-machine access. For each fixed format/period and target,
   measure callback service time and jitter (absolute deviation from expected rational
   interval), queue age (one verified monotonic clock domain), overrun/underrun, CPU,
   cancellation/close time and observed device discontinuity/timestamp-invalid flags.
   p50/p95/p99 + sample count and clock resolution; report provider buffer and loopback
   latency separately, no invented end-to-end latency. Use drift-aware integer
   timestamp arithmetic; no fabricated stamps for silence/invalid hardware time.
   Example engineering goal: p99 callback service <25% negotiated quantum (2.5ms at
   10ms), zero callback allocations and no unexpected underrun in controlled steady
   workload; a goal, not observed result or a hardware guarantee.
4. Inspect exact stable device identity, default route change and old generation
   rejection; no unauthorized fallback/microphone replay or transport. Capture
   authorization separate from monitor/send/TeamVoice downstream grants.

No production tag, device support, real-time latency/allocation claim until relevant
actual receipts. Separate backend and OS platform qualification.

Dependency contract: exact public MediaDevicesb6382d4ef02edff874bf79375434615fb938dcb7
(source c28fbfc5), readonly classes; no old compiler compatibility. The benchmark allocates
fixture AudioBlock classes within the measured region, so controller-only allocation must
be separately instrumented with preconstructed input descriptors.
