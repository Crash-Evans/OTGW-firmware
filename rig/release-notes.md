Upstream [`$TAG`](https://github.com/rvdbreemen/OTGW-firmware/releases/tag/$TAG) (commit `$UPSTREAM_SHORT`) with `rig/diyless-pins.patch` applied: OT-Direct master on GPIO35 (in) / GPIO36 (out), slave on GPIO13 / GPIO11, for the LOLIN S3 Mini with DIYLESS shields. The web UI shows the board as "Nodoshop OTGW Combo (ESP32-S3, DIYLESS pins)".

The firmware's git hash is `$PATCHED_SHORT`: the patched commit, built in CI and not pushed. This release's tag marks the fork commit that holds the workflow and the patch, not the firmware source.

**OTA from the OTGW2 web UI**

1. Download `$ZIPNAME` below.
2. Open `http://otgw2.local/update` (or `http://192.168.7.245/update`).
3. Drop the zip on the one-action box and start it. The page hands the unit to the safeboot updater, writes the firmware, waits for it to come back, writes the web files and checks the result. `settings.ini` is kept.

Do **not** use the page's "Install from GitHub" button: it installs the stock upstream build with the OTGW32 pins, and the boiler link drops.

**Rollback:** the same steps with the previous `-diyless` release's flash zip. If the unit does not boot, USB-flash that release's `-merged-full.bin` at 0x0.

| File | Use |
|---|---|
| `-flash.zip` | One-action OTA on `/update` |
| `.ino.bin` | Firmware only (manual form on `/update`) |
| `.littlefs.bin` | Web files only (manual form on `/update`) |
| `-merged-full.bin` | USB recovery flash at 0x0 (erases settings) |
| `SHA256SUMS.txt` | Checksums |

Built by [this run]($RUN_URL).
