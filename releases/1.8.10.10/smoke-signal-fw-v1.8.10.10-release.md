# Smoke Signal firmware 1.8.10.10 (24 Dec 2026)

Fixes buttons that did nothing.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. From a version before 1.8.10.9 the Wi-Fi chip is updated too, with one extra restart. Or flash the update image at
**0x17000** (main firmware only).

- Forgetting a Wi-Fi node, forgetting a saved Wi-Fi network and deleting a privacy zone now work.
- Includes everything in 1.8.10.9.

These changes have not been confirmed on a unit yet.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.10-at-0x17000.bin` | `f05128b8800df945d531a05e0e812a2bd6740e0859ebb875956389c4baea6fc1` |
| `smoke-signal-p4rev3-full-1.8.10.10.bin` (0x0, erases settings) | `41b22fa55e27ac3bc5c8850b74cb641428f249039c4669e9dfbc8e2191b00f93` |
| `smoke_signal.bin` (OTA) | `7c64a47b159d5070ee56003ec7e32d69d440c5f078ea2e0b8dfdaa032c2d61c3` |
| `network_adapter.bin` (C5, same as 1.8.10.9) | `f4ca70b0da4d58d232fddf67b81a3191c42b02515a77f56dc3a82e695bae6d26` |
