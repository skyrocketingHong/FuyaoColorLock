<p align="center">English · <a href="GUIDE_ZH.md">简体中文</a></p>

# Usage and Verification Guide

## Reading the Panel

The popover is laid out top to bottom as: **Color mode switching and lock -> Installation configuration -> Application settings and About**.

Click the menu-bar icon on the external display you want to inspect. Each open targets that screen by its system display ID. To view another screen, open **Other displays** (the dual-display icon at the top right). That manual pick sticks while the popover stays open; closing and reopening follows whichever screen you click on again.

If the source screen cannot be matched uniquely (for example, mirrored displays or an unsupported built-in screen), the panel asks you to pick a display rather than silently showing another one. Switching which display you view never changes any hardware setting.

| Section | What it shows |
| --- | --- |
| Color mode | Current native system mode: timing, pixel encoding, range, bit depth, and reported gamut. |
| macOS record | Saved WindowServer fields. These may be missing, stale, or conflicting; they are not live readings. |
| Switch mode | Other compatible native formats with an **Apply** button when the setter is available. The active format appears once in the summary; incompatible timings and driver-only entries stay read-only. |
| Previous target | An unresolved numeric mode ID saved by an older version. Because driver IDs shift across reconnects, it is never guessed into a color format; clearing it does not touch the display. |
| Refresh | Re-reads live state and checks enabled locks. Unlocked displays remain strictly read-only. |

Clicking **Apply** beside a compatible mode may briefly blank the screen during link renegotiation. The panel stays pending until two matching system readbacks confirm the change, or reports **Not confirmed**. Unavailable or undecoded timing/colorimetry fields are never guessed.

## Mode Lock Behavior

1. Apply your desired compatible mode and wait for system readback confirmation.
2. Turn on **Lock color mode**. When the live mode matches, the summary already shows the locked target; during a mismatch or wait, expand **Locked target** to inspect it. Each display has its own lock (off by default), and old numeric preferences are never silently promoted to an active lock.
3. Keep the app running (enable **Launch at Login** under **Application settings** to resume after reboot). After wake, reconnect, or format drift, the app searches for a unique current native mode matching the saved format and restores it if timing is still compatible—even if driver mode IDs changed after reconnecting.
4. A confirmed manual switch while locked updates the locked target. Turning the switch off stops automatic recovery without altering the current mode.

### Safeguards and Timing

- **Timing changes pause recovery**: If resolution, refresh rate, HDR, or VRR changes, restoration pauses instead of forcing your old timing back. Missing data, disconnected displays, and sleeping screens stay in a waiting or unavailable state.
- **Retry backoff and rate limit**: Failed attempts retry after 5 seconds and 15 seconds, then pause after three consecutive failures. A continuous recovery cycle caps automatic writes at 3 requests per 60 seconds. Confirmed recovery from sleep, session lock/unavailability, or disconnect starts a fresh bounded cycle; catalog read errors or brief disconnects caused by the app's own write do not reset the budget. A pause triggered by an unconfirmed manual change stays paused until you click **Retry** or toggle the lock.
- **Wake readiness**: **Waiting for the display and session...** after wake is temporary. Rather than trusting a single wake notification, the app verifies actual display power and session state and rechecks driver readiness for a bounded window so missed or out-of-order notifications cannot strand the lock in a sleeping state.
- **Polling cadence**: While any lock is enabled, lightweight checks inspect topology and connection state every second (including after long stretches on the lock screen), alongside native display-change callbacks. Full EDID and driver catalogs refresh every 20 seconds or on detected change. Repeated events do not push back an already scheduled restoration.

## Optional EDID Override

Under **Installation configuration**, **Prefer RGB** manages OS-level EDID overrides (it does not write to your monitor's EEPROM):

- **Export** (inside **Configuration details**): Saves a plist preview without touching the system, alongside change counts and the target file path.
- **Install**: Shows a change summary, asks for confirmation, and triggers the macOS administrator prompt. Existing plist keys are preserved and any original file is backed up before writing.
- **Restore**: Restores the original file byte-for-byte, or removes the app-installed file if none existed. If external edits are detected, restoration stops instead of overwriting them.

Overrides match by vendor and product ID, so one file can affect multiple monitors of the same model. Always reconnect the display after installing or restoring.

### CLI Generator

To generate a plist without installing it:

```bash
python3 scripts/patch-edid.py --name "Your display name" --outdir build/edid-override
```

The script exits with an error if the display is unavailable or its EDID fails validation. Inspect the generated file and back up any existing override before running the printed privileged install commands.

### What the Patch Changes (and What It Cannot)

The patch clears CTA YCbCr 4:4:4 and 4:2:2 flags and strips CTA YCbCr 4:2:0 video and capability-map data blocks while keeping other extensions and detailed timings intact. It **does not force** a specific bit depth, Full Range, SDR, HDR, sRGB, or P3—driver heuristics and unpatched blocks can still influence the negotiated link, so check the actual output after reconnecting.

## Manual Verification

### 1. Check Live Mode After Switching

1. Open the menu-bar icon on the target display, confirm the display name, and note the current **Color mode** summary before changing anything.
2. Apply an `RGB Full` entry under **Switch mode**. Verify `RGB Full` on the format line and check bit depth, HDR, and gamut below it (for example `8-bit · SDR · sRGB`); seeing `sRGB` alone does not confirm RGB Full encoding. Resolution, refresh rate, HDR, and VRR should remain unchanged.
3. Wait a few seconds for **Confirmed by system read-back.** (requires two matching reads 0.5 seconds apart within a 6-second window). **Not confirmed** is not a pass.
4. Click **Refresh** or press **⌘R**, expand **Display details** to confirm **Last read** updates, and check that **Color mode** still reads `RGB Full` (not `YCbCr` or `RGB Limited`).
5. Test persistence across sleep/wake or HDMI replug. For lock-screen testing, wait until the display powers down, then wake and unlock it and let readiness finish. With the lock off, this shows what macOS kept on its own; with the lock on, confirm restoration returns the live mode to the locked target.

If wake recovery stays stuck in waiting, inspect recent anonymous ModeLock logs (no display names, UUIDs, or EDID bytes are logged):

```bash
/usr/bin/log show --last 10m --info --style compact \
  --predicate 'process == "FuyaoColorLock" AND subsystem == "ing.fuyaoskyrocket.FuyaoColorLock" AND category == "ModeLock"'
```

No output means either no relevant event fired in the last 10 minutes or an older build is running.

### 2. Cross-Check Outside the App

- **macOS System Information**: Option-click the Apple menu -> **System Information** -> **Graphics/Displays**, or run:

  ```bash
  system_profiler SPDisplaysDataType
  ```

  Useful for verifying display identity and timing, though an `RGB` framebuffer or color depth field does not prove HDMI encoding or Full Range. See [Apple's System Information guide](https://support.apple.com/guide/system-information/system-information-syspr35536/mac).

- **Monitor OSD**: Open your monitor's Information / Input Signal menu for the active HDMI port and check whether the incoming signal reports `RGB` and `Full`. Picture presets named RGB, Full, or sRGB are settings, not signal measurements; if your monitor omits quantization range, treat hardware verification as unconfirmed.
- **Visual check**: Check grayscale gradients and near-black / near-white detail (for example with the [EIZO Monitor Test](https://www.eizo.com/library/basics/eizo-monitor-test/)) while keeping monitor picture settings fixed. Crushed blacks or clipped whites flag a problem, though a clean image alone cannot prove RGB Full because gamma, HDR, and monitor processing also affect it.

### 3. Verify an EDID Override Separately

1. Under **Installation configuration**, confirm it says **Installed. Reconnect the display to load it.**, then expand **Configuration details** and copy **File location**.
2. Optionally inspect the file in Finder (**⇧⌘G**) or validate the plist syntax (replace the placeholder with the copied path):

   ```bash
   plutil -lint "/paste/the/path/from/File location"
   ```

   `OK` only means the plist is valid syntax, not that macOS loaded it or outputs RGB Full.
3. Reconnect the HDMI cable, reopen the app, click **Refresh**, and repeat the live-mode and OSD checks. Installing the file alone is not proof that the display switched to RGB Full.
4. To undo an app-managed override, click **Restore...**, then reconnect and refresh. Restoring does not automatically reapply an earlier native connection mode. If external edits block restoration, inspect them rather than deleting the file blindly.
