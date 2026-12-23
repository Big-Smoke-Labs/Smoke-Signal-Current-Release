# Smoke Signal firmware 1.8.10.8 (23 Dec 2026)

Wi-Fi nodes help listen for ALPR cameras.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. This version includes a Wi-Fi chip update, which installs during start-up; the unit restarts once more. Or flash
the update image at **0x17000** (main firmware only).

- ALPR cameras are recognised by the way they look for a Wi-Fi network. Until now only the unit itself listened for that.
  Nodes with node firmware 1.0.6 now listen too, each on its own channels.
- Settings > Wi-Fi nodes shows which nodes need newer node firmware.
- Nodes with older firmware keep working as before.

These changes have not been confirmed on a unit yet.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.8-at-0x17000.bin` | `a0afaa0e7557630d28abefc7b2afac7b725d79644660e95b537893e4ebf87998` |
| `smoke-signal-p4rev3-full-1.8.10.8.bin` (0x0, erases settings) | `2fae75a0942dd8b4e9e3e4ba60caf48f70cd48495581056fe688f2c9b151b266` |
| `smoke_signal.bin` (OTA) | `13a5613bfd97f084e064edaf7c9a5fea76fbf04c3c4c1d1d31a6086a370f6fde` |
| `network_adapter.bin` (C5, new) | `88be4f7b1dee424716578651a5683415e61f5e4fa96adb04385ac005b64b27ed` |
