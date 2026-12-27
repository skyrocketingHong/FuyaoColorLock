<p align="center">English · <a href="README_ZH.md">简体中文</a></p>

<h1 align="center">Fuyao Color Lock</h1>

<p align="center">
  Native macOS menu-bar utility for checking and switching external display connection formats.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-13.0%2B-000000?logo=macos" alt="macOS 13.0+">
  <img src="https://img.shields.io/badge/version-27.0.1-4F6B00" alt="Version 27.0.1">
  <img src="https://img.shields.io/badge/Swift-6-FA7343?logo=swift&amp;logoColor=white" alt="Swift 6">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
</p>

Fuyao Color Lock reads the live connection mode of external displays on macOS and switches between supported formats through the native display API—without installing BetterDisplay. The menu-bar popover keeps live mode state, driver-advertised modes, and saved macOS WindowServer records separate so you can see what is actually active.

Only native modes that match your current resolution, refresh rate, HDR, and VRR state can be applied; everything else stays read-only. Confirmation relies on two matching system readbacks, which verifies what macOS reports rather than physically measuring the HDMI signal or panel gamut. The app does not touch ICC profiles, and automatic restoration only runs for displays where you explicitly enable Mode Lock.

## Features

- **Per-screen menu-bar popover**: Clicking the menu-bar icon on an external display automatically selects that display inside a fixed-size scrollable panel. Use **Other displays** to inspect another screen without changing any display settings.
- **Native format switching**: Uses QuartzCore's `CADisplay` with full 64-bit mode IDs and repeated readback checks to apply compatible modes (such as switching from YCbCr or RGB Limited to RGB Full).
- **Opt-in Mode Lock**: Independently locks a chosen format per display and restores it after wake, reconnect, or drift as long as the timing remains compatible. Unlocked displays are strictly read-only.
- **Optional Prefer RGB EDID override**: Previews, exports, installs (with macOS administrator authorization and automatic backup), and restores OS-level EDID overrides that strip YCbCr declarations.
- **Zero third-party dependencies**: Built purely with AppKit, SwiftUI, CoreGraphics, IORegistry, QuartzCore, and ServiceManagement, with English and Simplified Chinese localization.

## Prerequisites and Build

Requires Apple Silicon, macOS 13.0 or later, and an Xcode toolchain selected via `xcode-select` or `DEVELOPER_DIR`. Python 3 stamps the build metadata and runs the optional EDID script. The app itself has no Python dependency.

```bash
scripts/build-app.sh
open build/FuyaoColorLock.app
```

`scripts/build-app.sh` resolves the active SDK through `xcrun` (verified with macOS SDK 27.2 and Swift 6.4.2), builds an optimized `arm64` bundle (version `27.0.1`), and verifies its ad hoc signature before replacing the previous build. The app is not notarized. Newer macOS releases use native glass controls where available, falling back cleanly on macOS 13.

For a debuggable build with a separate identity, run `FUYAO_BUILD_PHASE=beta scripts/build-app.sh`. The output is `build/FuyaoColorLock Beta.app` with a matching `.dSYM` beside it. Beta retains debug symbols and the Swift `DEBUG` flag. The Beta identifier ends in `.beta` and the build number includes a 9 after its train. The release channel is the default.

Run `python3 scripts/stamp-build.py --lint` to preview both channels. Minor versions start at 0 for A and continue through Z to AA. Patches retain the train. Beta keeps the last published version. Before publishing, fetch all release tags and run `python3 scripts/stamp-build.py --release`. If the baseline, train, or counter differs, check the previous release bundle’s `Info.plist`.

## Quick Usage

1. **Switch a format**: Open the menu-bar icon on the target external display, review **Color mode**, and click **Apply** next to a compatible format under **Switch mode**. Wait a few seconds for **Confirmed by system read-back.** (a brief screen blank is normal).
2. **Lock the format**: After readback confirms the mode, turn on **Lock color mode** for that display and keep the app running (enable **Launch at Login** under **Application settings** if you want monitoring after reboot). Turning the lock off stops automatic recovery without altering the current mode.
3. **Optional EDID override**: Under **Installation configuration**, use **Prefer RGB** to export a plist preview, install it with backup, or restore the original file. Reconnect the display after installing or restoring. You can also generate a plist from the command line without installing it:

```bash
python3 scripts/patch-edid.py --name "Your display name" --outdir build/edid-override
```

For full panel explanations, Mode Lock retry/wake rules, EDID patch scope, and step-by-step verification commands (`log show`, `system_profiler`, monitor OSD, `plutil -lint`), see the [Usage and Verification Guide](docs/GUIDE.md).

## Architecture and Project Structure

SwiftUI renders the popover inside an AppKit `NSPopover`. CoreGraphics enumerates displays, IORegistry supplies timing tables and EDID blocks, SkyLight/CoreDisplay link displays to framebuffers and saved records, and QuartzCore's private `CADisplay` / `CADisplayMode` handle live snapshots and mode switching. Every request checks the runtime ABI and refreshes the native mode list before acting; unsupported APIs remain read-only.

| Path | Description |
| --- | --- |
| `Sources/FuyaoColorLock/` | Display catalog, native mode bridge, mode lock, EDID patching, settings, and UI |
| `Resources/` | `Info.plist` and English / Simplified Chinese localization strings |
| `scripts/build-app.sh` | Local `arm64` Beta and release builds with ad hoc signing checks |
| `scripts/test.sh` | Full offline regression test runner |
| `scripts/patch-edid.py` | Optional CLI tool to generate an EDID override plist |
| `Tests/` | Offline Swift and Python regression fixtures and tests |
| `docs/` | Usage guide, private API notes, and validation report |

## Related Documentation

- [Usage and Verification Guide](docs/GUIDE.md) ([简体中文](docs/GUIDE_ZH.md)) — Reading the panel, Mode Lock rules, EDID override details, and manual verification steps
- [Native Display Mode Implementation](docs/PRIVATE_DISPLAY_API.md) ([简体中文](docs/PRIVATE_DISPLAY_API_ZH.md)) — Static/runtime evidence for `CADisplay`, cache refresh, and safety checks
- [Validation and Acceptance](docs/VALIDATION.md) ([简体中文](docs/VALIDATION_ZH.md)) — Completed automated checks, implementation review, and manual acceptance checklist

## Privacy and License

All display data and preferences stay on your Mac. No display identifiers are transmitted. EDID export and installation happen only when you trigger them, with macOS handling administrator authentication and backups kept beside the override directory in `.FuyaoColorLock`.

Licensed under [AGPL-3.0](LICENSE) (`AGPL-3.0-only`).

## AI-Assisted Development

This project was developed with assistance from generative AI.

[![Vibe PR](https://raw.githubusercontent.com/fenxer/llm-things/main/stickers/vibe-pr.svg)](https://github.com/fenxer/llm-things/blob/main/stickers/vibe-pr.svg)
