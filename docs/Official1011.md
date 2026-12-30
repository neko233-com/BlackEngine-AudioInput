# Official Wang 1.0.11 scoped qualification

Public standard hosted Mac ARM64, CWANG=0, experimental in-tree Mach-O provider. Exact source-only scope; no physical microphone, real-time allocation, latency benchmark, Linux/Windows parity, or module release claim.

- Source commit `915163f673cf7e501345af7c5b2fe41795df2fad`; tree `fe892859b40d4ea5217a71e150707a4a16eb655d`.
- MediaDevices exact lock commit `b6382d4ef02edff874bf79375434615fb938dcb7`; lock SHA256 `1935a57643bb7e7ac25d40930eff2dc92b8d1d3454688aa009ff2956e3e314d5`.
- Wang official tag `v1.0.11`, compiler SHA256 `da1e03b7ec26f5a51114ba8cb23aaad987791f16a361fcdc2c4cd2a0422f9f9b`; target-specific release receipt SHA256 `7515e74d6a7ef41d7eb8e1fe5eaf632147aa6381407702826cabdab5a163d860`.
- Gate `0a7a6aeb201c2ce57e327e40896af16f2289ec4d`; [actual run 52740269751, attempt 1](https://github.com/neko233-com/BlackEngine-MediaDevices/actions/runs/52740269751).
- Independently verified evidence archive id `18235689320`, SHA256 `3696c16760a761005cea65502e4c1a94913c7da05c8878c95be8c3008396bcfa`; raw qualification receipt SHA256 `a931707c60cb64b1998dcf298a1bd4e7d51ab166fec0e7cb8ac526b15c6738b3`.
- Exact strict ownership check: pass. Source VM 5/5, WBC 5/5, native 5/5. Includes deterministic 2048-block cursor stress, owner/generation/consent and exact PCM lifecycle controls. Native target probe actual; compiler stock empty PATH, installed dependency post-acquisition Git-only with transport disabled.

The qualification binds the above source tree, not a later unrelated source change. This documentation-only update leaves module code, tests and lock unchanged. No throughput or real-device measurement is inferred from functional test counts.
