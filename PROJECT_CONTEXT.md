# DeskNames project context

Status reviewed on November 10, 2026.

## Purpose

DeskNames is a local macOS productivity utility that combines desktop names with window arrangement tools. The original goal was to name virtual desktops. The project expanded into saved layouts, snapping, keyboard controls, and background routing for new windows.

The current product is version 0.6.0, build 28. It is a native Swift, SwiftUI, and AppKit menu bar application with a small Objective-C bridge. It uses Carbon for global shortcut registration and Accessibility for window inspection and manipulation.

## Repository and working copy

The canonical working copy is the DeskNames folder under the external drive's Project directory. On the development Mac, the mounted location is `/Volumes/Extra/Project/DeskNames`. The Desktop's Project folder is a symbolic link to `/Volumes/Extra/Project`, so both paths refer to the same files.

The installed application is `/Applications/DeskNames.app`. It is separate from the source checkout and is not updated by editing source files. Build with `./build.sh`, quit a running copy, and install the resulting app deliberately.

The repository began with commit `072457d`, titled `DeskNames 0.5.0`, dated November 2, 2026. Earlier experiments and packaged outputs exist outside the canonical checkout in the original development chat's workspace. The repository contains the complete current build sources, tests, icon resources, build script, license, notices, and an early source backup. Personal runtime preferences and saved window arrangements are deliberately outside Git.

## Implemented behavior

### Names and desktop navigation

Names and colors follow stable Space UUIDs rather than desktop numbers. Mission Control labels use Accessibility geometry from the expanded native strip. Labels hide when geometry is compact, unavailable, or inconsistent. Full-screen Spaces keep native labels. Desktop jumps select the destination thumbnail directly, so intermediate desktops are skipped, but Mission Control still appears briefly.

### Layout capture and restore

New captures store exact frames, normalized fallback frames, screen bounds and work areas, display profiles, per-window desktop identities, desktop positions, and front-to-back order. The editor can participate in the capture. Capture rechecks topology before replacing an existing layout.

Matching starts with live identity and then uses unambiguous app/title matches. Ambiguous windows are skipped. Manual restore can visit saved desktops, gather windows if enabled, and raise windows to reproduce overlap order. Automatic restore changes visible-desktop geometry while preserving focus and does not restore stacking. Missing-app launch cannot recreate unsaved content.

Exact geometry is preferred when resolution is unchanged, including when the Dock or menu bar changes the work area. Resolution changes use a reported fitted fallback. Legacy layouts remain readable but need a new save for the added metadata.

### Smart panes and window commands

Seven presets are available: Two columns, Three columns, Four columns, Four quarters, Two rows, Wide + stack, and Focus. Command-drag previews targets and snaps on mouse release. Cancelling, changing desktops, competing writes, and stale sessions must not trigger a late snap.

Edge and corner snapping are independently optional. Direct commands include halves, quarters, thirds, maximize, center, size changes, restore previous size, and next/previous display. Original-frame history is bounded and belongs to the current app session, separate from persistent saved layouts.

### New-window routing

Rules match an app bundle identifier and optionally a title substring. The user's explicit choice was to move a window only when it opens. Routing does not continually enforce a destination.

Existing windows are baselined. Rule edits and periods when another operation prevents routing do not create a backlog of windows to move later. A bounded observation period lets metadata settle. Automatic transfers use the native background path on supported systems and verify the result. They never use a simulated drag fallback.

### Screen awareness

Exact screen UUID matching comes first. Equivalent replacement monitors can use vendor/model profiles and desktop positions. Identical connected displays use spatial roles, and ambiguous destinations are refused. Shared pane presets apply by monitor model rather than serial number. Pure tests cover replacement and repeated-model assignments, but live hardware validation remains incomplete.

## Decisions to preserve

- New installs start with the owner's shortcuts and edge snapping on (owner decision, December 2, 2026). Upgrades never gain new behavior, and other automatic behaviors remain opt-in.
- Window routing is new-window-only and must respect later manual movement.
- Automatic operations preserve focus and do not silently fall back to desktop traversal.
- Manual restore and automatic restore have different stacking behavior.
- Missing or ambiguous windows and displays produce reported skips or refusals.
- Preserve user preferences and existing layout files during tests and upgrades.
- Keep native bridge attribution in source and in the app bundle.
- Distinguish recorded native tests, pure tests, and untested hardware behavior.

## Current validation and limits

The original build 22 validation recorded successful build/signature checks, self-tests, pane session tests, and a native overlapping-window restore test. A native external-app test on build 21 verified TextEdit routing without changing the active desktop or rerouting a manually moved window. Build 22 retained that transfer path and added monitor assignment tests.

Only one physical screen was connected during that work. Cross-monitor transfer, reconnects, and simultaneous identical-monitor mapping remain unverified on hardware. Global hotkey delivery through a physical keyboard also remains a user check. App-specific Accessibility constraints and private macOS API changes remain compatibility risks.

The preview is ad hoc signed and is not notarized. Version 0.6.0 adds downloadable distribution and signed Sparkle updates; Apple notarization remains unavailable without Developer ID membership. The build script targets Apple Silicon and macOS 14 or later; native background transfer support is narrower. No broad OS compatibility claim follows from the deployment target.

## Next work

1. Connect two monitors and test cross-screen manual moves, layout restoration, active desktop preservation, and monitor disconnection/reconnection.
2. Test two identical monitors and an equivalent replacement monitor. Verify ambiguity handling rather than accepting a guessed assignment.
3. Confirm configured global shortcuts with a physical keyboard.
4. Test fresh-install Accessibility permission flow and representative third-party apps.
5. Decide supported macOS versions based on native testing, then plan signing, notarization, and distributable releases.

## Relationship to computer use

DeskNames organizes windows and Spaces. It does not create a separate input session, virtual machine, or enforced boundary for an AI agent. A future agent-workspace feature is an idea only, not an implemented capability. Desktop switching and manual restore can change the user's view even though background routing is designed to preserve it.

## Start future work

Read this document, README.md, README.txt, and docs/architecture.md. Inspect the current Git state before changes. Run the calculation and pane tests after changes to their behavior. Reserve native layout and desktop-navigation checks for a time when temporary windows or visible desktop transitions are acceptable. Update validation notes with the exact build, environment, test, and remaining gap.

## Pane interaction update — November 10, 2026

Four columns, preset selection/cycling shortcuts, pane placement shortcuts, and opt-in linked pane resizing are implemented. Shared divider handles resize aligned neighboring windows together and save normalized divider positions only after verified completion; cancellation or app constraints roll back participating windows. Snaps and direct window size actions use short easing transitions and respect Reduce Motion. Existing saved shortcut bindings are preserved, with new suggestions opt-in. `--pane-interaction-test` exercises native fixture animation, cancellation, shared resize persistence, and constrained-neighbor rollback; external-app gesture and physical-monitor coverage must still be verified separately.

## Motion update — build 24

Direct halves/thirds/fourths/quarters and Command-drag now share monitor work-area, gap, custom-divider, and backing-pixel calculations. Animation uses distance-sensitive ease-out and display-frame deadlines. Latest placement requests replace pending ones; cancellation waits for the previous writer before starting a replacement. Frame streams reuse identity-validated AX references, and completion avoids a synchronous external window census. Enhanced UI is temporarily suppressed for the entire animation or linked-drag session only when already enabled, then restored to its prior state, including cancellation and error cleanup.

Linked handles are reused between scans and detect aligned standard shortcut layouts as well as the active guide. Linked writes are batched and paced against display deadlines. Active-preset divider changes persist; inferred layouts retain adjusted ratios for the current session without changing the chosen guide. The opt-in linked-resizing setting and existing shortcut bindings are preserved.

`--movement-session-test` adds native cancellation/retargeting/restore-history and shared-divider coverage. See docs/smooth-movement-report.md for measured external-app results and hardware limits.


## Command-drag and motion correction — build 25

The build 24 report established final bounds, not consistently smooth animation. A read-only Claude Code review using `claude-opus-5-5`, authorized by the user for project source/documentation, identified stale overlay state, mouse-up target lag, unrelated clicks cancelling placement, and serialized external-app writes. Build 25 clears hidden overlay state, isolates highlight animation from geometry, fixes the hosting frame, updates hover from pointer events, resolves the final mouse-up position, and lets unrelated clicks leave a placement running. New drags can be admitted after an existing placement finishes.

External writes are serialized per application instead of globally. Unchanged dimensions are skipped. Windows shrink before moving and grow afterward; live TextEdit testing reproduced a 73-point height shortfall from the old size-first order. The final build eliminated that correction pass. Transitions use smoothstep easing, finish directly when frame writes exceed two display intervals, and give receiving apps up to 120 ms to settle before compatibility retry. This does not establish smooth resizing in every third-party app.

All five test modes passed. The final installed executable SHA-256 is `211156a04bed308fc5f071d63000fe358df0b568d602f38fad204a31c9db6cea`. Live TextEdit thirds, fourth column and corner commands matched their target exactly, without compatibility retries. Physical monitor coverage remains one 5120×1409-point work area at scale 1, reporting 144 Hz. See COMMAND_DRAG_REVIEW.md for measurements and limits. User-approved Code spacing is 0 points; other runtime preferences and saved layouts were preserved. Linked resizing remains opt-in and was tested in isolated native fixtures.

The user subsequently tested physical Command-drag on the installed build and confirmed that it fills correctly and feels better.


## Control panel — build 26

The existing shortcut action 100 now opens a DeskNames control panel with Pane layouts and Desktops tabs. Existing shortcut bindings are retained; the suggestion for a new installation is Control–Option–Command–Space to avoid Finder. All seven layouts are illustrated, searchable, and selectable by click or arrows/Return. The panel captures the active desktop before activating DeskNames, shows its name and current layout, and rechecks the desktop identity/current status before saving. Changing a preset preserves spacing; selecting the current preset preserves custom dividers. It honors explicitly shared monitor presets and labels that scope. It changes pane guides, not existing window positions. Escape restores previous-app focus; Settings opens the full editor. Desktop switching remains available in its own tab.

Build 26 validation: build/signature checks and `--self-test` passed on the final executable; `--movement-session-test` passed with the new popup preset-selection tests before the final height-only adjustment. Those tests cover all seven choices, preserved spacing/custom dividers, another desktop left unchanged, and stale/busy target refusal. Live UI checks verified arrow/Return selection of Four columns, reopening with the saved choice, search/Return restoring Three columns, desktop-tab search with no-result Return, and Escape dismissal. The final popup visibly fits all seven cards. Existing Accessibility approval was renewed after installation. Runtime preferences compare unchanged after the temporary selection test, and saved layout bytes are unchanged. Physical global-shortcut confirmation for this build is pending; automated shortcut injection did not open the panel. Installed executable SHA-256: `100a1b37f1ce9d7d5cae273482193494677a889645b62ffcfcc385cbb0c0b94c`.


## Utility window behavior — build 27

The user confirmed build 26's physical control-panel shortcut, but reported that the full editor appeared with it. Build 27 starts without creating or presenting the full editor. The menu-bar icon and app reopen route to the compact panel; opening that panel hides an existing editor before activating DeskNames. Only the panel's explicit Settings action creates/shows the editor, and that window is not restorable by AppKit. Closing the panel does not reopen the editor.

Build 27 passed build/signature verification and `--self-test`. Live checks opened the compact panel, explicitly opened Settings, returned to the panel from that editor, and dismissed with Escape. Computer Use then reported `noWindowsAvailable`, confirming the editor was hidden instead of reappearing. Equivalent Accessibility approval was renewed. Installed executable SHA-256: `b8f082fdeff1edf3a2bc739bfbc79d76cbd59191ef3b9a33efbc25afd1a353c3`.


## Public preview distribution — 0.6.0, build 28

The user requested a public GitHub presentation, sample-only media, Homebrew/Mac downloads, and automatic updates, and confirmed they do not have paid Apple Developer membership. Distribution must therefore remain explicitly unnotarized; no Gatekeeper/quarantine bypass is included. A pinned Sparkle 2.10.1 framework handles manual update checks and opt-in automatic checking/download/installation. Feed and archive signatures are required before extraction; signed-feed validation does not expire. System profiling is disabled. The dedicated private key stays in the Mac Keychain under account `local.desknames.app`; only its public key is committed.

The rewritten README uses an actual control-panel view rendered with fictional sample data, plus clearly labeled illustrated GIF/MP4 assets. No personal screen recording or saved preferences/layouts are published. `scripts/render-demo.sh` reproduces those assets. The build downloads a checksum-pinned official Sparkle release. `scripts/package-release.py` creates the ZIP, checksums, signed appcast and generated cask. The new GitHub build workflow compiles/tests on an Apple Silicon macOS runner without signing secrets. See docs/releasing.md for the repeatable local signing/publication process and future notarization requirements.

Release preparation passed build, code-signature validation, self-tests and pane-session tests. Official Sparkle generate_appcast signed the ZIP/feed with one local Keychain approval; the independent CryptoKit verifier accepted both original artifacts and rejected modified archive/feed copies. Archive SHA-256: `4d999cfb5b431c136493cfb84d2aac46219faba93e2d64a3f04c6a67696fadb9`. Marketing PNG and representative animation frames were visually inspected and contain only fixture content. Public endpoint, Homebrew and live updater validation follow publication; do not infer an installation/relaunch test from signature checks alone.

Publication and live validation are now complete: v0.6.0 and the Homebrew tap are public, a disposable Homebrew installation matched the release, and a simulated older updater-enabled copy completed the actual Sparkle download/install/relaunch path. Main `/Applications/DeskNames.app` is build 28 and reports up to date. Stale Accessibility approval required an app-specific reset and re-add; the user then confirmed the physical shortcut and enabled window controls. Existing preference values and layout bytes were preserved. GitHub Actions did not start because of an account billing lock, so CI is not reported as passing. See [release validation](docs/release-0.6.0-validation.md) for exact evidence and limits.

## First-install setup and spacing migration

The compact panel now offers three skippable welcome steps for genuinely new installations: Accessibility, suggested shortcuts, and a pane layout. A persisted step resumes interrupted setup; finishing or choosing Set up later dismisses it permanently. Eligibility is captured from the app's persistent preference domain before Store, Sparkle or migration initialization. Any saved preference, including unknown or false values, suppresses new onboarding. Existing saved arrangements also suppress it.

Global shortcuts and automatic behaviors remain opt-in. One click in welcome enables the suggested window, pane and desktop shortcuts without replacing custom bindings. Command-drag guides and desktop labels retain their existing defaults. Edge snapping, linked resizing and routing remain off until enabled. The control panel offers an optional Launch DeskNames at login toggle backed by SMAppService.mainApp; it only registers after an explicit toggle and displays pending approval or errors.

Accessibility continues to use the existing live AXIsProcessTrusted polling, so granting permission needs no relaunch. When DeskNames is not trusted, the permission button resets only its own bundle identifier’s Accessibility record before opening the standard macOS prompt/settings. This restores prompting after a stale approval from an older signature. Distribution remains unnotarized, with manual first-open approval and no quarantine or Gatekeeper bypass.

The owner requested one exception to preserving existing preference values: saved desktop and monitor pane gaps of exactly 12 pt migrate once to 0. Other settings, custom gaps and unknown JSON fields are retained. A migration version prevents changing a deliberate later choice of 12 pt. Malformed stores are left untouched and skipped permanently, so repairing one later cannot cause newly chosen gaps to migrate. Manual grid tiling also starts at 0 pt. Migration runs only during normal app startup, before pane models load.

The branch validation is summarized below; the integration validation is recorded in `docs/integration-0.7.0.md`. Pure tests cover gating/resume/skip, shortcut opt-in, defaults, both pane stores and repeated migrations, plus injected login-item state. Offscreen marketing fixtures exercise the actual welcome view without registration or permission requests. Native Gatekeeper, TCC approval, login/logout, physical keyboard shortcuts and monitor behavior still require a disposable account or VM check.

An initial test run exposed an isolation bug: two older workspace fixtures used standard preferences, and the initial migration placement in LayoutController.init could write the live migration flag and eligible pane gaps. Review caught this after that run. Migration was moved to normal application startup, both fixtures now use an isolated suite, and a regression assertion prevents model construction from migrating preferences. Live impact was not inspected or repaired, to avoid further access to the owner's domain. Do not infer that the initial run preserved live preferences.

Final worktree verification on macOS 26.6.2 arm64 passed `DESKNAMES_SIGN_IDENTITY=- ./build.sh`, the full `--self-test`, `codesign --verify --deep --strict`, generated-cask Ruby syntax, and `--render-marketing build/first-run-preview --panels-only`. All five welcome states were rendered; visual inspection confirmed the pane page shows all seven choices and launch-at-login without scrolling. The final executable SHA-256 is `a623a40125b3bbb7169c559cb9034ba8a1e37306ddd886ad75b5c453c473057b`. This validates the final code and fixtures, not native install or permission approval.


## Robustness integration, 0.7.0 build 31

The source on `v0.7-robustness` now combines shortcut recovery, covered divider handles, anchored pane ranges, conservative window compatibility and first-install setup. The final integration preserves bounded asynchronous discovery and writer cleanup while capturing pane input before discovery. Eligibility metadata errors invalidate incomplete layout censuses. Chord monitors recover when Accessibility trust changes. The owner-requested permission button resets only DeskNames' own Accessibility record when untrusted before prompting.

The final local build and signature checks passed. `--self-test`, `--pane-session-test`, `--pane-interaction-test` and `--movement-session-test` passed with isolated storage. `--window-refresh-test` exited 1 with `FAIL: Accessibility is required for the external refresh test.` Its external recovery assertions remain unverified. No installation, desktop switching, release changes or publication occurred. See `docs/integration-0.7.0.md` for merge decisions, cross-review defects, exact output, executable hash and remaining checks.

## Simpler saved-window controls (unreleased, after 0.7.0)

The control panel has a third tab, Saved windows, that saves or restores the current desktop and holds the saved layout's options, including automatic restore. Settings shows the same card on Layouts & windows, always explains the empty state, and folds rarely used controls into More options and Arrange windows now. Settings pages are one `SettingsPage` enum. The settings window uses `.moveToActiveSpace` and recenters on the control panel's screen when it is on another screen. Validation: build, `--self-test` with isolated storage, and offscreen fixture renders (`--render-marketing --panels-only`) passed. Settings placement across desktops and monitors and the live Save/Restore buttons in the panel are not yet checked in the running app.

## Shortcut defaults and original desktop (unreleased, November 16)

New installs use the owner's 28 shortcut bindings, still opt-in. Existing custom bindings remain unchanged unless Restore default shortcuts is used. Number-row and numpad digits share recording, validation and chord identity; both physical keys register with Carbon. The original UUID-less macOS desktop receives a stable display-scoped identity so pane-layout selection works without adding a second desktop. A sole native Main display alias also resolves to its physical UUID. Legacy empty-ID names and saved layouts resolve conservatively in memory without rewriting files on load.

Build, isolated self-tests, native pane-session tests and signature verification passed on macOS 26.6.2 arm64. The actual preset-selection method passes all seven choices against a single UUID-less desktop fixture. Native Carbon accepted both numeric aliases under one action ID; physical key delivery and the friend's native state remain unverified. The local app and test ZIP are in `build/shortcut-fix/`; nothing was installed or published. See [validation and remaining limits](docs/shortcut-defaults-and-primary-desktop.md).

## Unified controls and setup checks (unreleased, November 16)

Quick controls and detailed settings now share one native window with Back navigation. General holds menu-bar icon/name visibility, hide-on-deactivate, startup and updates. Explicit cold launch and running-app reopen recover the controls with the icon hidden and shortcuts disabled. Background login/service launch descriptors suppress that recovery opening. Window routing, General preferences, settings views and conflict inspection have separate source modules.

Welcome and keyboard settings check enabled macOS symbolic shortcuts and occupied global Carbon combinations, including both physical numeric variants. Own successful registrations are excluded, temporary probes are released, incomplete checks are distinct, and binding edits or enable/reapply cannot retain a stale result. App-local shortcuts and registration owners cannot all be discovered.

The canonical optimized build, full isolated self-tests, native one-window session test and signature verification passed. Isolated normal-app UI checks confirmed setup conflict detection, Customize/Back progress, General settings, Command-comma, preference persistence and cold-launch recovery before UI inspection. The installed app and personal preferences were preserved. The friend’s native single-desktop condition, physical key delivery, actual login startup and hide-on-deactivate remain separate validation limits. See [the validation report](docs/control-center-and-shortcut-checks.md). The combined local preview is in `build/control-center/`; no installation or publication occurred.

## Published 0.8.0, build 32 (November 16)

The owner requested direct main publication and a new release. Application commit `ba78f47`, release commit/tag `e8417db` / `v0.8.0`, and feed commit `4038430` were pushed without force. The release script built with the stable DeskNames Release certificate, passed self-tests, verified archive/feed signatures, published and downloaded the archive, then updated the feed and Homebrew cask. The public archive hash and feed bytes match the signed local artifacts. An independent verifier rebuilt the exact application commit and passed isolated tests, native window checks and rendered fixture inspection.

The installed 0.7.0 app successfully offered 0.8.0 through Check for Updates and displayed the release notes. The offer was dismissed without installing; installation/relaunch is not claimed. GitHub Actions remained manually disabled, so verification was local. See [release evidence](docs/release-0.8.0.md).

## Edge-resize spanning and on-by-default shortcuts (December 2, 2026)

The owner asked for a way to widen a window across panes and preferred the native edge resize over a move gesture. Holding Command while dragging a window edge now highlights the panes whose centres the frame covers and snaps to their bounding box on release. A first attempt that spanned from the pane where Command was pressed during a move was dropped at the owner's request, so Command-move behaves as before.

The owner also asked that new users start with their setup. A brand-new install (empty preference domain) enables the 28 default shortcuts and edge snapping on its first launch. Existing installations are unchanged. Linked resizing stays off by default; the owner found its divider handle distracting.

`--self-test`, `--movement-session-test` (including a new Command edge-resize case) and `--pane-session-test` passed on macOS 26 arm64. A physical edge drag was not exercised by automation.
