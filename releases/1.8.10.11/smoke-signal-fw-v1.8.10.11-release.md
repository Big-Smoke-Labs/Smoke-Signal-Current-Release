# Smoke Signal firmware 1.8.10.11 (24 Dec 2026)

Better coverage when a Wi-Fi node is missing, and no old reports.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. Or flash the update image at **0x17000** (main firmware only).

- A node that stops reporting now gives its channels to the other nodes after a minute, and gets them back when it returns.
- Networks a node saved up while it couldn't reach the unit are no longer logged at the wrong place. Node firmware 1.0.8
  stops saving them up; for older nodes the unit ignores the first 25 seconds after they come back.
- Includes everything in 1.8.10.10.

These changes have not been confirmed on a unit yet.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.11-at-0x17000.bin` | `7ab316a0d514da755a267b922bd31af79909d4d0947762268e7a096f634b99a1` |
| `smoke-signal-p4rev3-full-1.8.10.11.bin` (0x0, erases settings) | `3064ccaeae268d6fcf33663e27c94e4e701e411ca92bfea031887170d5c47ee5` |
| `smoke_signal.bin` (OTA) | `3f00d9056beb4521ad9490e47a6306c7bf1c32780954c22c85d3f204e42acdc2` |
| `network_adapter.bin` (C5, same as 1.8.10.9) | `f4ca70b0da4d58d232fddf67b81a3191c42b02515a77f56dc3a82e695bae6d26` |
