# Smoke Signal firmware 1.8.10.9 (24 Dec 2026)

One Wi-Fi node can listen for Axon gear on Bluetooth full time.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. This version includes a Wi-Fi chip update, which installs during start-up; the unit restarts once more. Or flash
the update image at **0x17000** (main firmware only).

- The unit accepts a node running the Axon firmware (node firmware 1.0.7). That node listens to Bluetooth only, and its
  finds use the same alerts, Scope and distance as the unit's own.
- The other nodes share out the Wi-Fi channels without it.
- Includes everything in 1.8.10.8.

These changes have not been confirmed on a unit yet.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.9-at-0x17000.bin` | `5337275d4780bb166413ffe9519f899c1128b688b40c22dedbb2e0a2a6e2f167` |
| `smoke-signal-p4rev3-full-1.8.10.9.bin` (0x0, erases settings) | `073995eda7f8c0787a7d55ab60e2964c6444b924e8c71822f047bd1eabfe2eed` |
| `smoke_signal.bin` (OTA) | `68e610b2200d316bdebfb6ddc28cdbb75377ed4cb288883be4ae715f5b82633c` |
| `network_adapter.bin` (C5, new) | `f4ca70b0da4d58d232fddf67b81a3191c42b02515a77f56dc3a82e695bae6d26` |
