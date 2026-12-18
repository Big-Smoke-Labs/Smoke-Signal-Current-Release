# Smoke Signal firmware 1.8.10.4 (17 Dec 2026)

Tap an alert for more.

**Install:** on 1.8.10.3, **Settings > About > Check for updates > Install update** (this is the first release to
come that way). Or flash the update image at **0x17000** as usual.

### The red alert banner opens a page
- **Tap the banner** to open a page about the alert. A round **X** in its top-right corner only dismisses it (before,
  a tap anywhere dismissed). The banner says "Tap for details", or "Tap to open the Scope" for police gear.
- **Police gear opens the Scope** (`ui_alertinfo.c` `ui_scope_open()`), like the app's (app 0.1.2 `scope.dart`):
  - heading up, the car in the middle; rings 25 / 75 / 150, 100 / 250 / 500 or 250 / 500 / 1,000 ft (10 / 25 / 50,
    25 / 75 / 150 or 100 / 150 / 300 m with metric), whichever holds the farthest device;
  - a dot where the locator puts each device, with its uncertainty circle; two faded dots when the left and right
    of the road can't be told apart yet; a dashed ring when only the distance is known;
  - while moving faster than 2 m/s a fitted device is aimed at by bearing from the GPS; otherwise by the unit's clock
    position (it keeps the last good heading), the same rule as the app;
  - the device from the banner is ringed and its row outlined; beside the scope, every piece of police gear heard in
    the last minute, nearest first: name, "about 130 ft • 2 o'clock • getting closer", band, radio, dBm, "not heard
    now" after 5 s;
  - updated twice a second; sized to the screen (checked at 1280x800 and 800x480).
- **Every other alert opens an alert page** (`ui_alert_open()`):
  - the title and detail; **What this is** (ALPR, police gear, gunshot sensor, camera glasses, KARR, tracker,
    deauth, evil twin, skimmer, BLE spam, cellular, aircraft, drone);
  - **Details:** when, where you were, the device's address, Wi-Fi or Bluetooth, maker, what it matched as and how,
    confidence, signal with a rough distance;
  - during a wardrive, **Show on map** and **All details** for that device from this drive's log (the existing views);
    otherwise a line saying they appear once a wardrive is running;
  - police gear found some other way (a POSSIBLE match) gets a **Scope** button.
- The banner now carries the whole alert (kind, position, signal), not just its text.

### Check on hardware
1. On 1.8.10.3: Settings > About > Check for updates offers **1.8.10.4**; Install update; after the restart About
   shows 1.8.10.4 (and it stays after 2 minutes and another restart).
2. Next red banner: tap it. The page (or the Scope for police gear) opens; Close returns to the screen. The X on a
   banner only dismisses it.
3. Police gear: does the dot sit where the officer / car is? Compare with the app's Scope at the same moment.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.4-at-0x17000.bin` | `be9a8364fba0b148b1f384c9c9d51c9d9b1f27cc47538d9308b0a5c9381cb400` |
| `smoke-signal-p4rev3-full-1.8.10.4.bin` (0x0, erases settings) | `6aff75141938ee10dc666fcdbfffe0e22dfc1c8bd8bb98aaa4cb6a6cf150ba69` |
| `smoke_signal.bin` (OTA) | `6f06eaab1c9aee4850b9be6aa886b94c122f3223cb8caa7bfba0608af2e10272` |
| `network_adapter.bin` (C5, same as 1.8.10.2) | `4a541ed7f5ade8724218d5e4aa5b36fa62457c6746931dd40d16b91f46b0e658` |

Build: no new warnings. UI simulator: banner, alert page and Scope rendered at 1280x800 and 800x480.

Contact: contact@bigsmokelabs.com
