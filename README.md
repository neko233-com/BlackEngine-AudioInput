# BlackEngine-AudioInput

English | [简体中文](README-CN.md)

Optional BlackEngine audio input extension, independently versioned, MIT licensed.

**Status: documentation-only initial repository.** No microphone capture provider, compiled
library or production API is published yet.

The first planned implementation is a pure Wang bounded synthetic PCM16 little-endian
48 kHz mono capture controller, with exact MediaDevices owner/device-generation/session
validation, monotonic timestamps and sequence, preallocated ring, whole-block overrun
accounting, and independent capture/monitor/send routes. Monitor and send default off;
enabling a route must not replay earlier frames. No implicit device access or transport.

Real microphone permission, device enumeration and typed native WASAPI/Core Audio
providers are separate post-language-release work. The future stock path must meet
CWANG=0, avoid obsolete raw-pointer bridges, and qualify each actual target independently.

Development starts against the verified public MediaDevices dependency and official
Wang compiler. No release tag until actual strict and synthetic lifecycle tests pass.
