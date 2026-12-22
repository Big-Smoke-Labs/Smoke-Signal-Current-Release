# Smoke Signal firmware 1.8.10.5 (22 Dec 2026)

ALPR alerts, a Scope app, 12 Wi-Fi nodes, and fixes for the screen freezing after a drive and flashing.

**Install:** **Settings > About > Check for updates > Install update**. It installs the main firmware **and a new
Wi-Fi chip build**; both are needed for 12 nodes and the ALPR alerts. The screen still flashes during this one
download, because the old firmware is doing it. Or flash the update image at **0x17000** and copy
`network_adapter.bin` to `smoke/c5/` on the SD card.

### Fixes
- **Screen freeze after long drives:** saving a drive could starve the screen. Saving now runs in the background at
  the lowest priority, and the summary page does its sums much faster.
- **Top networks** in the summary missed networks first heard late in a long drive.
- **Screen flashing** while settings are saved or an update downloads.
- New log `smoke/logs/slow-ui.txt`: a line whenever the screen stands still for 2 seconds or more.

These fixes have not been confirmed on a unit yet.

### ALPR cameras get their own alert
- Flock-type cameras rarely run a network. They keep asking "any network?" on every channel, and that is now what
  the unit listens for:
  - **ALPR camera** (red banner, ALPR sound): Flock Safety's own address, or an address range seen on Flock cameras
    **and** a request built the way those cameras build it.
  - **Possible ALPR camera** (red banner, ALPR sound): the address fits, the request doesn't confirm it.
  - Common Wi-Fi modules that are also in laptops and TVs: listed on the Defense screen only, no banner.
- 18 more address ranges, and the camera battery's Bluetooth name (`Penguin-` and ten digits).
- Credit: address list and request layout from the community detectors (@NitekryDPaul, DeFlockJoplin,
  colonelpanichacks/flock-you).
- **Limit:** a camera that isn't transmitting can't be heard, and Wi-Fi nodes don't pass this kind of signal on yet;
  the unit's own Wi-Fi chip does the listening.

### Scope is an app
- **Scope** is on the home screen where Settings was. It stays open until you leave it. Its badge counts the police
  gear heard in the last minute. **Settings** is the gear at the top right of the home screen.
- Tapping a police-gear banner opens the Scope with that device singled out. If the Scope is already open, a new
  device is singled out there and no banner covers it.

### Phone status in the top bar
- Green **Phone** while the app is connected; dim **no phone** when the link is on and the paired phone isn't there;
  nothing when the link is off or no phone was ever paired.

### 12 Wi-Fi nodes
- Up to **12** paired nodes (was 8). Paired nodes and their settings are kept. Node firmware stays 1.0.5.

### Files

| File | SHA-256 |
|---|---|
| `smoke-signal-p4rev3-update-1.8.10.5-at-0x17000.bin` | `8080b0977ed6af52e677db1b68595af38288da2893fe0af1f32c2e46db2826c5` |
| `smoke-signal-p4rev3-full-1.8.10.5.bin` (0x0, erases settings) | `8788f8bd7836e273c31e8a98c793eb339f4ae423bec014a1872283b4310000c7` |
| `smoke_signal.bin` (OTA) | `fac8cd2b778597c3eba7e2ef4858cedc1a499953597cddde8e0e457678943b2c` |
| `network_adapter.bin` (C5, **new build**) | `b4b908d480152695d4523953b85e9dd4ace0fb6c064c3641438f084c7ca9006a` |
