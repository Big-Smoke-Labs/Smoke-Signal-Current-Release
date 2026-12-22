# Smoke Signal firmware 1.8.10.6 (22 Dec 2026)

Replaces 1.8.10.5: everything in that release, plus a fix for its update.

**Install:** **Settings > About > Check for updates > Install update**, then keep the unit powered for 2 minutes after it
starts. Or flash the update image at **0x17000**.

### Fixes
- Updating the main firmware and the Wi-Fi chip together went back to the old main firmware.
- The unit could keep restarting with "no SD card" after a Wi-Fi chip update until its power was removed. Restarts now
  wait for the SD card to finish, and a card that doesn't answer is switched off and on.
- If the Wi-Fi chip fails 3 starts in a row, the unit starts without it and says so instead of restarting for ever.

These fixes have not been confirmed on a unit yet.

See the 1.8.10.5 notes for ALPR alerts, the Scope app, phone status and 12 nodes.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.6-at-0x17000.bin` | `25376b59c7ef69efde987c598fe0e9d36eef9bc888c1f941dfd96c28300fd223` |
| `smoke-signal-p4rev3-full-1.8.10.6.bin` (0x0, erases settings) | `de4a4794b4ff7570607d5d927bb637cbcc1bf8fae075abe69a05949324d07d3f` |
| `smoke_signal.bin` (OTA) | `02a8c20d599805c3305b85326384f05998fff4b94c19770c54857f002188f748` |
| `network_adapter.bin` (C5, same as 1.8.10.5) | `b4b908d480152695d4523953b85e9dd4ace0fb6c064c3641438f084c7ca9006a` |
