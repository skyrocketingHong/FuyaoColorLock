<p align="center">English · <a href="VALIDATION_ZH.md">简体中文</a></p>

# Validation and Acceptance

Beta and release share the same source. Verify Beta uses `-Onone -g -D DEBUG` and keeps its matching `.dSYM` outside the app. Release uses `-O`. Verify the bundle identifier, display name, `FuyaoBuildTrain`, numeric `CFBundleVersion`, signature, and deployment floor in both packages.

The checks below refer to the previous Apple Silicon build, version `1.0` (build `7`), targeting macOS 13.0+ with macOS SDK 27.2 and Swift 6.4.2.

## Completed Automated and Read-Only Checks

Build 7 fixes native mode cache refreshing and background lock recovery. The native-mode, mode-lock, and display-model suites were run for this change; evidence for unchanged display-selection, layout, and EDID modules carries over from their last relevant runs.

- **Display selection (8 groups)**: Auto-selection on every open, keeping a manual pick while open, disconnection without silent substitution, delayed catalog arrival, reused CG IDs, ambiguous/unsupported screens, negative screen origins, menu-bar top edges, vertically stacked displays, and switching an open panel across screens.
- **Read-only AppKit/catalog probe**: Found 3 screens with unique system IDs and 3 exact catalog matches (no names, IDs, or coordinates printed). Does not replace real clicks on multi-monitor menu bars.
- **UI source review**: Checked concise copy, single display of current mode and operation feedback, secondary display switcher, long-text wrapping, disabled states, and stable identity keying for duplicate monitor names.
- **Display model (8 groups)**: Missing timing, incomplete/conflicting records, mode identity, legacy preferences, and unique EDID matching.
- **Native connection modes (7 groups)**: Full 64-bit mode IDs, exact timing compatibility, fresh identity/target checks, repeated readback, mutation gate exclusion, plus Objective-C mock tests for stale current/available caches, repeated refreshes, and rejecting missing or mismatched `update` signatures before reading getters.
- **Mode locks (33 fake-backend groups)**: Persistence, compatibility, identity, backoff, shared-gate contention, and per-display sleep/session recovery—including background scheduling without manual reconciliation, long lock-screen stays, repeated refreshes, startup with offline locks, catalog recovery, automatic vs. manual pauses after reconnect, read failures not resetting retry budgets, brief disconnects during an in-flight write, and another display reconnecting mid-write. Uses isolated preferences and never calls the real setter.
- **Targeted bug reproductions**: Before the fixes, the old bridge failed the stale-cache mock, the old scheduler failed the no-notification timing test, the old lifecycle failed to rearm an automatic pause after confirmed reconnect, and the old lifecycle stayed stuck asleep on a missing-wake case. All four pass after the changes (controlled code reproductions, not physical sleep/wake runs).
- **Panel layout (12 checks)**: Varied screen origins, narrow/short visible frames, invalid dimensions, and shrink-only adjustments while visible.
- **EDID patching**: 5 Swift regression groups with byte-for-byte parity against Python on 3 synthetic fixtures, plus 8 Python EDID tests covering extension preservation, offsets, checksums, and plist structure.
- **Unprivileged install plans (8 groups)**: Installing and restoring with or without an original file, external edits, symlinks, unusual path characters, damaged backups, and exclusive locks. Scripts ran only inside temporary test directories; generated administrator AppleScript was compiled but never executed.
- **Read-only hardware catalog and native probes**: Found 3 external displays with unique EDID matches (2 exposed an active driver timing; 1 exposed supported timings without an active timing ID), live modes, and compatible switching candidates on all 3 displays. Setter signatures were verified without calling them.
- **Release bundle check**: Optimized `arm64` bundle compiled and passed ad hoc signature verification with English and Simplified Chinese resources. Mach-O `LC_BUILD_VERSION` explicitly records SDK `27.2` separately from minimum deployment target `macOS 13.0`.

## Implementation Review Summary

- Static analysis of BetterDisplay 5.1.1 plus read-only runtime probes confirmed the `CADisplay` route (see [Native Display Mode Implementation](PRIVATE_DISPLAY_API.md)).
- UI follows a fixed-canvas, internally scrolling native popover with selectable technical values, explicit pending/unavailable/conflicting/unconfirmed states, and no clickable action for unsupported modes.
- Panel order is: color mode switching & lock -> installation configuration -> application settings & About. Newer macOS uses native glass controls and scroll-edge effects (macOS 27 uses item-based alerts); older supported systems retain fallback controls.
- Screen picking uses public AppKit IDs and the click's mouse screen; right-click **Open** remembers the original right-click screen, and ambiguous/mirrored sources never silently pick another screen.
- Wake recovery runs a bounded read-only readiness check loop per display. Main-queue sleep, wake, and session callbacks enter the main actor synchronously; unknown readings do not open a new recovery budget, and automatic pauses stay distinct from unconfirmed manual-change pauses.
- Enabled locks run lightweight 1-second topology/connection checks alongside CoreGraphics callbacks, while full catalogs stay on a 20-second cadence unless changes occur. Every native snapshot, write preflight, and confirmation read calls the validated `update` refresh method first. Notice-level logs record anonymous state/pause transitions only, with no display identity or mode parameters.

## Observed Startup Recovery (2026-10-29)

A read-only probe found one enabled lock whose saved target was unique, writable, and timing-compatible while the current system mode differed. After gracefully restarting build 6 into build 7 without altering saved targets, build 7 automatically restored that lock: anonymous logs progressed from `retryScheduled` at `19:36:48.531` to `restoring`, then `confirmed` and `matching` at `19:36:50.729` (UTC+8), roughly 2.2 seconds later. A follow-up refreshed read confirmed 1 matching lock, 0 pending restorations, and 3 awake displays with readable native modes. This is a single startup observation, not a latency guarantee.

No menu-bar click, screenshot, administrator installation, lock-screen/sleep cycle, or manual mode switch was executed in that check. The real setter ran only because the restarted app restored the user's already-enabled lock.

## Remaining Manual Acceptance Checklist

1. **Multi-screen menu-bar picking**: Click the icon on each display and check header/details. With display A open, click display B's icon and confirm it switches immediately to B. Right-click **Open** should follow the right-click screen. Outer frame stays fixed with internal scrolling.
2. **Manual display switching and edge cases**: Pick another display manually, wait for a refresh to confirm it sticks, then close and reopen on another screen to verify auto-selection resumes. Check disconnects, mirroring, long/duplicate names, small screens, English and Simplified Chinese, light/dark mode, and keyboard navigation.
3. **Mode switching and readback**: Confirm unsupported modes cannot be clicked. Apply a compatible native mode, verify the pending state, and confirm two matching readbacks are required (timeout must not show success). Saved WindowServer records must never appear as live measurements.
4. **Mode Lock across real sleep/wake**: Lock the Mac, wait for screens to power down, wake and unlock, and wait for readiness to finish before checking live mode vs. locked target. Also test staying awake on the lock screen for over a minute, reconnecting after an automatic pause, and multi-monitor cases where one screen stays asleep. Verify turning the lock off stops restoration, incompatible timing changes stay waiting, and an unconfirmed manual change does not immediately snap back to the old target.
5. **EDID override workflow**: Export first and inspect the change summary and path. Confirm installation and restoration require explicit confirmation and macOS administrator authorization. Turn Mode Lock off when evaluating an EDID override on its own.
6. **Physical verification**: After installing or restoring an EDID override, reconnect the display and inspect actual output (including monitor OSD). Also check **Application settings** and the standard **About** panel.

## Reproducing Local Checks

```bash
scripts/test.sh
scripts/build-app.sh
```

Tests write temporary artifacts under `build/` or auto-cleaned temp directories and exit non-zero on failure. `scripts/build-app.sh` only replaces `build/FuyaoColorLock.app` after compilation and signing pass. Neither command installs an EDID override or changes any display mode.
