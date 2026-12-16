# Smoke Signal firmware 1.8.10.3 (16 Dec 2026)

Updates from GitHub, no freeze after long drives.
Built on 1.8.10.2 (phone-link fixes included). **NOT YET RUN ON HARDWARE.**

**Install:** flash the update image at **0x17000** (settings, keys and the phone bond kept). After that, updates
can come from the unit itself. The Wi-Fi chip file is the same as 1.8.10.2's: if 1.8.10.2's C5 build isn't on the
unit yet, **Check for updates** offers it.

### Update from GitHub (Settings > About)
- Releases are published to the public repo **`Big-Smoke-Labs/Smoke-Signal-Current-Release`** (firmware files and
  notes only). `latest.json` sits at the top of that repo and each version's files (`smoke_signal.bin`,
  `network_adapter.bin`, the 0x17000 and full images, these notes) are in `releases/<version>/`; the unit reads them
  from GitHub's raw file server (`raw.githubusercontent.com`).
- **Check for updates** (needs home Wi-Fi) reads `latest.json` and shows the installed and
  latest versions, the one-line notes, and whether the Wi-Fi chip has a newer build.
  - Main firmware: newer when the version is higher. A test build (`1.8.10.1-usbdiag1`) counts as older than its
    release, so it's offered the release.
  - Wi-Fi chip: compared by SHA-256 with `smoke/c5/network_adapter.bin.installed` (the last file the unit
    installed). If that file isn't there (the C5 was flashed some other way), the update is offered as "installed
    version unknown".
- **Install update** (refused while a drive is running or still saving):
  1. Wi-Fi chip, if offered: downloaded to `smoke/c5/network_adapter.part`, checked, then renamed to
     `network_adapter.bin`, where the next start installs it exactly as before (one extra restart).
  2. Main firmware: downloaded straight into the spare app slot, the same as the setup page's OTA upload. The unit
     cannot write the 0x17000 image to itself (that image contains the running app); writing the spare slot is the
     equivalent and keeps settings and keys the same way. The 120 s confirm / automatic rollback applies.
  3. Restart.
- Every file's size and SHA-256 are checked against `latest.json`; a mismatch, a short download or an image that
  fails ESP-IDF's own check is refused and nothing changes. File names in `latest.json` must be plain names.
- HTTPS with the certificate bundle; redirects are followed (up to 6).
- Component `ss_fwupdate` (new); `ss_logic/ss_fwver.c` (version compare, `latest.json` reader) host-tested.

### No more frozen screen after a long drive
- **Cause:** Stop on the screen ran the whole stop on the screen's own task: closing the files and writing
  `Summary_*.csv`, one line per device. A long drive meant a long freeze. The
  freeze guard was held off for 90 s, so it never stepped in.
- **Now:** Stop hands the work to a short-lived task. The button shows **"Saving drive... 12,000 / 40,000"** and the
  rest of the screen works. The summary pops up when the save is done. Start, and a second Stop, wait until the save
  finishes ("Still saving the last drive").
- **Restart** (Settings > About) with a drive running saves it the same way, then restarts.
- The summary file is written without holding the wardrive lock (nothing changes the summary once the drive is
  closed), so screens that read it don't wait either. 32 KB write buffer (was 16 KB).
- The log now says how long the stop took: `wardrive stopped: N rows; closing and saving took N ms` and
  `summary: ... written in N ms`.
- If two stops race (screen and phone), the second one returns without doing anything twice.
- Freeze-guard hold-off during a stop: 300 s (was 90 s).

### Check on hardware
1. Flash at 0x17000. Settings > About shows **1.8.10.3** and the new **Check for updates** button.
2. On home Wi-Fi, tap **Check for updates**: it should say up to date for the main firmware. If the Wi-Fi chip is
   older or unknown, it offers it: install it, and the unit should restart twice and come back with Wi-Fi working.
3. Long drive, then **Stop** on the screen: the button counts while saving, the screen stays live, and the summary
   pops up at the end.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.3-at-0x17000.bin` | `08b5f3ccd53a48501078056c5a09bc4a99515697bb0a55fdce272e8bc0483c7b` |
| `smoke-signal-p4rev3-full-1.8.10.3.bin` (0x0, erases settings) | `0365ac1a0a3441ef2cec6c4f2387624ed0f0cb41701d2aeb4f17ccd70b81b7ad` |
| `smoke_signal.bin` (OTA) | `b0d3e0266481e00cc8772b13e65939258b85c081c12329ba69b68ee326673041` |
| `network_adapter.bin` (C5, same as 1.8.10.2) | `4a541ed7f5ade8724218d5e4aa5b36fa62457c6746931dd40d16b91f46b0e658` |

Host tests: 9,361 checks, 0 failures (plain and ASan). UI simulator: About tab checked at 10.1".

Contact: contact@bigsmokelabs.com
