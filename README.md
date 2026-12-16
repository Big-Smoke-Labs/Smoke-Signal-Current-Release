# Smoke Signal: current firmware release

This repository holds the **latest firmware for Smoke Signal**, the in-vehicle wardriving and blue-team unit
from [Big Smoke Labs](https://bigsmokelabs.com). Each version's files are in its own folder under
[`releases/`](releases), and [`latest.json`](latest.json) always describes the newest one.

Smoke Signal units running **1.8.10.3 or later** update themselves from here.

## Updating a unit

### From the unit (1.8.10.3 and later)

1. Join the unit to your home Wi-Fi.
2. Stop any wardrive.
3. Open **Settings > About** and tap **Check for updates**.
4. If there's an update, tap **Install update**.

The unit downloads the new firmware, checks it, and restarts. Your settings, keys and logs are kept.

The Wi-Fi chip is updated the same way when a new version is included. It installs during start-up, and the
unit restarts once more.

If a new version doesn't start properly, the unit rolls back to the previous one by itself.

### From the setup page

Open the setup page, go to the **Firmware** tab and upload `smoke_signal.bin` from the newest folder in `releases/`.

### Over USB (first install, or recovery)

Use the [web flasher](https://bigsmokelabs.com/flash) or esptool at 115200 baud.

| File | Flash at | Notes |
|---|---|---|
| `smoke-signal-p4rev3-update-<version>-at-0x17000.bin` | `0x17000` | Normal update. Keeps settings and keys. |
| `smoke-signal-p4rev3-full-<version>.bin` | `0x0` | Full install. **Erases settings and keys.** |

## Files

In `releases/<version>/`, plus `latest.json` at the top:

| File | What it is |
|---|---|
| `latest.json` (top folder) | Newest version, file sizes and SHA-256 checksums. The unit reads this to decide whether to update. |
| `smoke_signal.bin` | Main firmware, for updates from the unit or the setup page. |
| `network_adapter.bin` | Wi-Fi chip (ESP32-C5) firmware. |
| `smoke-signal-p4rev3-update-<version>-at-0x17000.bin` | USB update image. |
| `smoke-signal-p4rev3-full-<version>.bin` | USB full-install image. |
| `smoke-signal-fw-v<version>-release.md` | Release notes. |

Each file's SHA-256 is listed in `latest.json` and in the release notes. The unit refuses any file that doesn't
match.

## Contact

contact@bigsmokelabs.com
