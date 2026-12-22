# Smoke Signal firmware 1.8.10.7 (22 Dec 2026)

Touch works right after a drive; faster map and drive summary.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. Or flash the update image at **0x17000**.

- After a long drive the screen could take several seconds to notice a tap. The map kept redrawing the whole trail
  behind the summary pop-up. It now stands still there, and is much cheaper to draw everywhere else.
- The drive summary shows its totals first and fills in the rest while the screen stays usable. Long names in the list
  are cut to one line; tap a row for the whole name.
- `smoke/logs/slow-ui.txt` now notes stalls of 1 second or more.

These changes have not been confirmed on a unit yet.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.7-at-0x17000.bin` | `0a571590378b146717b4406634fd271db0ce93c660d7c27ab03763d8820c45fe` |
| `smoke-signal-p4rev3-full-1.8.10.7.bin` (0x0, erases settings) | `42eb7644beed0bc684c97d8cf7fff567d907368f4ce7392b8f3ef13f9e3577a8` |
| `smoke_signal.bin` (OTA) | `52007a9f46a6851ef1424aba67bd669fc44d965325b0a57c17098bd7825d0c8d` |
| `network_adapter.bin` (C5, same as 1.8.10.5) | `b4b908d480152695d4523953b85e9dd4ace0fb6c064c3641438f084c7ca9006a` |
