<p align="center">English · <a href="PRIVATE_DISPLAY_API_ZH.md">简体中文</a></p>

# Native Display Mode Implementation

Reviewed on 2026-10-29. This note keeps static binary evidence, read-only runtime probes, and untested physical writes clearly separated.

## Background and Static Evidence

The public [BetterDisplay CLI](https://raw.githubusercontent.com/waydabber/betterdisplaycli/main/betterdisplaycli.swift) sends JSON over `DistributedNotificationCenter`. Its [CLI docs](https://github.com/waydabber/BetterDisplay/wiki/Integration-features%2C-CLI) expose `connectionMode`, while the actual switching runs inside the main BetterDisplay app. FuyaoColorLock's initial commit (`cff69aa`) talked to BetterDisplay the same way; when that dependency was removed, no native writer was added to replace it.

Static inspection looked at the official [BetterDisplay 5.1.1 release](https://github.com/waydabber/BetterDisplay/releases/tag/v5.1.1) (published 2026-10-06; DMG SHA-256 `533ce08c91a02e0fdca2bc0e461404968ab18d32bbd9fd3314218e1a8d51c1de`, extracted main binary SHA-256 `682befb88bb5f199cb2568a4aa91ffc683c7e4141216eba72418a52512e0204e`). BetterDisplay was neither installed nor launched.

| ARM64 call site | Operation |
| --- | --- |
| `0x100a89db8` | `+[CADisplay displays]` |
| `0x100a89ed8` | `displayId`, matched to the CoreGraphics display ID |
| `0x100a8953c` | `availableModes` |
| `0x100a8b2c0` | `CADisplayMode.internalRepresentation` (64-bit mode ID) |
| `0x100a8b304` | `setCurrentMode:`, passed a native mode object |

Finding this QuartzCore path overturned an earlier assumption that macOS had no direct native mode-setting API—checking only CGS, SLS, and IOConnect had missed `CADisplay`.

## Read-Only Runtime Check

Read-only probes inspected method encodings and called getters on three external displays:

- `setCurrentMode:` encodes as `v24@0:8@16` and has no return value.
- Mode ID, width, height, and bit depth return `UInt64`; refresh rate returns `Double`; color fields return objects; VRR and virtual flags return `Bool`.
- Across the three displays, `availableModes` returned 197, 295, and 438 modes. Filtering to exact current resolution, refresh rate, HDR, and VRR left 6, 5, and 6 compatible modes.

Getters were read and the setter ABI was verified, without invoking the setter. No display names, serial numbers, or raw EDIDs are recorded here.

## Refreshing the CADisplay Cache

A follow-up static check on 2026-10-29 showed that BetterDisplay calls `-[CADisplay update]` before reading modes or preparing a write (same 5.1.1 ARM64 binary):

| `update` call site | Subsequent call on the same display object |
| --- | --- |
| `0x100a89530` | `availableModes` (`0x100a8953c`), then `currentMode` (`0x100a897b8`) |
| `0x100da53ec` | `currentMode` (`0x100da5410`) |
| `0x100a889bc` | Mode-setting helper (`0x100a889cc`) |

Selector stub `0x100ed3020` resolves to `update` (local runtime encoding `v16@0:8`). BetterDisplay also hooks CoreGraphics display reconfiguration callbacks rather than relying solely on notifications.

Inspecting the loaded system binary confirmed that `currentMode` reads a process-local cache and only invokes `CA::Display::Display::update()` when an internal dirty flag is set. `update()` fetches display-server data, unpacks mode tables, swaps the cached `ModeSet` and current mode, and posts KVO notifications. No direct mode-setting call appeared inside that function (indirect provider and MIG paths were not exhaustively audited). Internal struct offsets and flags are implementation details, not an ABI FuyaoColorLock relies on.

FuyaoColorLock's bridge now validates and calls `update` before every native snapshot, confirmation readback, and write preflight. If `update` is missing or its signature mismatches, the native snapshot is rejected rather than returning stale cached values. Calling `update` never changes the display mode. Objective-C mock tests cover stale current/available caches, repeated refreshes, and rejecting missing or invalid `update` signatures before any getter runs, without touching a real display setter.

Note that the running GUI process's internal cache was not inspected directly, so this confirms the caching mechanism and the missing refresh step without claiming it was the sole cause of any specific past recovery failure. Physical switching and sleep/wake acceptance remain separate from cache-refresh verification.

## Independent Implementation

`CoreDisplayModes.swift` resolves `CADisplay` dynamically, validates the runtime ABI, and reads native mode objects. It contains no BetterDisplay code and does not need BetterDisplay installed.

Before calling the setter, the app checks stable display identity, expected current mode, and a freshly refreshed list of compatible modes, passing only a uniquely matched native mode object. Missing capabilities, reused CG IDs, and stale targets are rejected. Native mode changes and EDID installation share a single mutation gate.

After a request, two complete matching reads 0.5 seconds apart within a 6-second window are required for system confirmation; any later drift or disconnect clears that confirmation. System readback confirms what macOS reports, not the physical HDMI signal or panel gamut.

Private APIs can change across macOS updates; unsupported encodings automatically drop back to read-only. Physical mode switching, visual checks, and HDMI RGB Full verification are left to manual testing. Local analysis outputs stay in the Git-ignored `build/research/` directory and are excluded from the app bundle and repository history.
