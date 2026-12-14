# DIYLESS rig: nightly beta builds

The rig (hostname `OTGW2`) is a LOLIN S3 Mini with DIYLESS OpenTherm shields
running upstream OTGW-firmware 2.0 betas with one change: the OT-Direct pin map.

| File | What it is |
|---|---|
| `diyless-pins.patch` | The only change to upstream: `src/libraries/Platform/src/boards.h`, master in/out GPIO35/36, slave in/out GPIO13/11, board name "... DIYLESS pins" |
| `release-notes.md` | Template for each release's notes |
| `../.github/workflows/rig-nightly-beta.yml` | The nightly workflow |

## What the workflow does

Every night at 03:17 UTC (and from **Actions > Rig nightly beta build > Run workflow**):

1. Finds the newest upstream tag `v2.x.y-beta.N` on rvdbreemen/OTGW-firmware
   (or the tag typed into the Run workflow box).
2. Stops if this fork already has a release `<tag>-diyless`.
3. Clones upstream at that tag and applies the patch with `git am --3way`.
4. Checks the pin map really took (35/36 defined, OT-Direct still built from those macros).
5. Builds esp32-combo with `build.py` and checks that the four images exist and carry "DIYLESS pins".
6. Publishes release `<tag>-diyless` with the flash zip, `.ino.bin`, `.littlefs.bin`,
   `-merged-full.bin` and `SHA256SUMS.txt`, and closes any open `rig-build` issue.

If step 3, 4 or 5 fails, it opens an issue labelled `rig-build` (or comments on the
open one) with the stage and the log tail, and publishes nothing.

## Refreshing the patch after a conflict

```bash
git clone https://github.com/rvdbreemen/OTGW-firmware.git fw && cd fw
git checkout v2.0.0-beta.NNN                     # the tag named in the issue
git am --3way ../rig/diyless-pins.patch          # fix the conflict in boards.h
git add src/libraries/Platform/src/boards.h && git am --continue
git format-patch -1 --zero-commit --no-signature --stdout > ../rig/diyless-pins.patch
```

Commit the new patch to `dev` on this fork and run the workflow again (Actions > Rig nightly beta build > Run workflow; leave the tag blank for the newest beta).

## Installing a release

See the notes on each release: upload its `-flash.zip` on `http://otgw2.local/update`
(one-action box). Never use the page's "Install from GitHub" button: it installs the
stock OTGW32 pin map. Rollback is the previous release's zip the same way.
