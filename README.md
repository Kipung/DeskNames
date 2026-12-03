<div align="center">

# DeskNames

**Give every desktop a name. Give every window a place.**

A quiet macOS menu-bar utility for named desktops, visual pane layouts, and remembered window arrangements.

**Apple Silicon · macOS 14+ · Free and open source (MIT)**

[**Download for Mac**](https://github.com/Kipung/DeskNames/releases/latest) · [Install with Homebrew](#install) · [User guide](README.txt) · [Report a bug](https://github.com/Kipung/DeskNames/issues)

<img src="docs/media/panes-demo.gif" width="760" alt="Illustrated demo: choosing Three columns in the DeskNames panel, Command-dragging three sample windows into the guides, saving the arrangement, moving windows with keyboard shortcuts, restoring the saved arrangement, and jumping to a desktop named Read">

<sub>Illustrated demo with fictional sample windows, drawn with DeskNames’ own pane geometry. Not a screen recording. <a href="docs/media/panes-demo.mp4">MP4 version</a>.<br>DeskNames is an unnotarized public preview. See <a href="#install">Install</a> before first launch.</sub>

</div>

## What it does

DeskNames lives in the menu bar. Open its compact panel to pick a pane layout for the current desktop, or switch to another desktop by name. Search, click, or use the arrow keys and Return. Settings opens in the same window, with Back to return to the quick controls. Right-click the menu-bar icon for Settings and visibility options.

- **Seven pane layouts:** two, three, or four columns; quarters; rows; wide + stack; and focus.
- **Command-drag to fit:** hold ⌘ while dragging a window and drop it into a pane.
- **Command-drag an edge to span:** hold ⌘ while dragging a window's edge into the next pane; it snaps to cover both. Keep going to cover more. Panes are edge-to-edge by default; spacing is adjustable per desktop.
- **Resize neighbors together:** an optional shared divider adjusts windows on both sides.
- **Name your desktops:** names and colors follow Space identities, with labels in expanded Mission Control.
- **Remember arrangements:** save where every window sits on a desktop, including overlap order, and put them all back in one step after things get messy. Restores can run automatically when you enter a desktop. Optional routing sends a newly opened window to its chosen desktop once.
- **Pin a window:** a pinned window follows you to whichever desktop you switch to, landing a moment after the switch. Pin with ⌃⌥P or from the panel’s Desktops tab; pins last until DeskNames quits.
- **Ready on first launch:** keyboard shortcuts and screen-edge snapping are on for new installs, and every binding can be changed. Upgrades keep your existing settings.

### Keyboard shortcuts

On a new install, the shortcuts below are **on** from the first launch. Turn them off in the welcome panel or in **Settings → Keyboard shortcuts**, where you can also change any of them. Upgrading keeps your current bindings and on/off setting. Under **Shortcut options**, **Add suggested window shortcuts** and **Add suggested pane shortcuts** fill missing bindings without replacing your choices. **Restore default shortcuts** replaces the binding set while keeping the on/off setting. The welcome shortcut step checks for conflicts automatically; **Customize shortcuts** opens the same keyboard settings, and Back returns to setup.

| Action | Suggested shortcut |
| --- | --- |
| Open the DeskNames panel | ⌃⌥⌘ Space |
| Save / restore this desktop’s arrangement | ⌃⌥S / ⌃⌥R |
| Pin / unpin the focused window | ⌃⌥P |
| Left / right / top / bottom half (press again to cross to the next display that way) | ⌃⌥← / → / ↑ / ↓ |
| Upper / lower quarters | ⌃⌘← / → and ⌃⌥⌘← / → |
| Thirds | ⌃⌥1, 2, 3 |
| Maximize / center / restore previous size | ⌃⌥↩ / ⌃⌥/ / ⌃⌥⌫ |
| Move the window into pane 1–4 | ⌃⌥⌘1 … 4 |
| Equal fourths | ⌃⌥⌘⇧1 … 4 |

Every binding can be changed. Desktop jumps, pane-layout cycling, preset selection, and display movement start unbound. The [user guide](README.txt) lists all defaults.

The conflict check reports enabled macOS shortcuts and combinations currently registered globally. Use **Recheck** after changing another app’s shortcuts. It checks both number-row and numpad variants, releases its temporary checks immediately, and does not enable shortcuts or change system settings. Some app-specific shortcuts cannot be detected, and the check cannot identify which other app owns a registration.

Keep the same modifiers held between pane-placement shortcuts to span a range. For example, press 3 then 4 with ⌃⌥⌘ held to fill panes 3 through 4, including the gap. Reverse order works too; 2 then 4 fills panes 2 through 4. The first press places immediately, and each later press selects a new endpoint from that first pane. Release a modifier to start fresh. Your saved pane bindings work without re-recording, including custom number keys. Other presets use the bounding rectangle of the selected panes.

> [!NOTE]
> Selecting a pane preset changes the guides; it does not rearrange every open window at once. The separate tiling and restore commands handle arrangements.

<p align="center"><img src="docs/media/control-panel.png" width="420" alt="DeskNames control panel with the Pane layouts tab open, showing seven layout cards for a fictional desktop named Create, with Three columns selected"></p>

<p align="center"><sub>The actual control panel, rendered with fictional sample data.</sub></p>

## Install

You need a Mac with Apple Silicon (M1 or later) running macOS 14 or later.

### Step 1: Get the app

**With Homebrew** (paste into Terminal):

```sh
brew install --cask kipung/desknames/desknames
```

**Or download it:**

1. Download **DeskNames-VERSION-arm64.zip** from the [latest release](https://github.com/Kipung/DeskNames/releases/latest).
2. Double-click the ZIP, then drag **DeskNames.app** into your **Applications** folder.

### Step 2: Allow it to open (first time only)

DeskNames is an **unnotarized preview**. Its maintainer does not have paid Apple Developer membership, so Apple has not checked this app through notarization. Homebrew installation and signed updates do not change that. Only approve opening it if you trust the project and its download. DeskNames does not remove quarantine or disable Gatekeeper.

1. Open **DeskNames** from Applications. If macOS blocks it, dismiss the warning with **Done** or **OK**. Wording varies by macOS version.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to *“DeskNames” was blocked to protect your Mac*, click **Open Anyway**, then confirm with your password or Touch ID.
4. Confirm **Open** or **Open Anyway** in the dialog that appears.

On macOS 14 you can instead Control-click **DeskNames.app** in Applications and choose **Open**. Apple explains this in [Open a Mac app from an unknown developer](https://support.apple.com/en-us/102445).

### Step 3: Turn on window controls

The welcome panel opens on a brand-new install. After that, click the **DeskNames icon in the menu bar** (top right of your screen) to open the panel. Existing preferences skip the welcome flow.

1. Click **Open Accessibility settings** and turn on **DeskNames** in the list. macOS may ask for your password. Return to the panel; it detects approval automatically without a relaunch.
2. Click **Continue**. The suggested shortcuts are already on; click **Turn shortcuts off** if you don't want them.
3. Continue to the pane step, choose a layout, and click **Use this layout**. Hold ⌘ while dragging a window to drop it into a pane, or hold ⌘ while dragging its edge to stretch it across panes. Choosing a layout does not move existing windows.

Every step is optional. **Set up later** dismisses setup; the same choices remain available in Settings or the control panel. **Launch DeskNames at login** is an optional toggle in the pane step and **Settings → General**. Keep the app in Applications before enabling it. If macOS requires approval, use **Open Login Items**. Routing, linked resizing, automatic restore, and automatic update installation remain opt-in.

Pane spacing defaults to 0 pt. On the first launch of this update, saved desktop and monitor pane gaps of exactly 12 pt change once to 0. Other gaps and layout choices stay intact. You can choose 12 pt again in **Settings → Smart panes** and it will remain saved.

### Troubleshooting

- **No “Open Anyway” button:** open DeskNames once first (Step 2.1). The button only appears after macOS blocks an attempt, and it stays for about an hour.
- **Window controls stay off after an update, even though DeskNames is turned on in Accessibility:** the approval may refer to an older app signature. Select DeskNames in the Accessibility list, remove it with the **–** button, then use **+** to add the current copy from Applications and turn it on. Return to the panel to check the live status. Releases signed with the same certificate are intended to retain approval, but a changed signing identity or local build can require it again. When you click Enable Accessibility while DeskNames is not trusted, it resets only its own Accessibility approval before prompting again.
- **Shortcuts do not fire:** check that **Settings → Keyboard shortcuts** is enabled and Accessibility is allowed. Check that the action has a binding, and use **Shortcut options → Add suggested window shortcuts** or **Add suggested pane shortcuts** if it is missing. The page reports registration conflicts; change a conflicting shortcut there or in the other app. Finish or cancel any shortcut recording, which temporarily pauses shortcuts. Focus an ordinary, non-full-screen window for window commands. Default pane shortcuts use **Control–Option–Command–1 through 4**. Number-row and numpad digits work alike. Use **Shortcut options → Restore default shortcuts** to replace an older binding set. Try the same command from Settings to distinguish a key conflict from an app that refuses window movement.
- **Launch at login stays pending:** use **Open Login Items** in **Settings → General** to approve DeskNames in System Settings. Registration errors appear beside the toggle. Moving or deleting the app can invalidate its registration.
- **Can’t find the menu bar icon:** it may be hidden by your preference or behind the notch. Open DeskNames from Applications again to show the control center, including after quitting. In **Settings → General**, turn on **Show DeskNames in the menu bar**. You can also hide desktop names beside the icon, or choose whether the window hides when switching apps. Login-item launches remain in the background.
- **Intel Mac:** not supported.

To check a download, compare it with `SHA256SUMS.txt` from the release. The Homebrew [tap](https://github.com/Kipung/homebrew-desknames) checks the archive automatically. It is maintained by this project; DeskNames isn’t in Homebrew’s official cask list. The [0.6.0 validation report](docs/release-0.6.0-validation.md) has the tested install and update details.

## Updates

**Settings → General** includes **Check for Updates…**, **Check automatically**, and **Download and install updates automatically**. On its second launch, DeskNames asks once whether to check for updates automatically. Automatic installation **starts off**. You can change both settings at any time.

Updates use [Sparkle](https://sparkle-project.org/). Both the feed and archives are verified with the embedded Ed25519 public key, and downloads use HTTPS. Update signing is separate from Apple notarization: this preview is still unnotarized after an update. Builds from before the updater was added need a one-time manual upgrade.

Homebrew users can also run:

```sh
brew update
brew upgrade --cask desknames
```

## Privacy

- Desktop names, shortcuts, pane preferences, rules, and saved arrangements stay on your Mac.
- No accounts or analytics. DeskNames does not request Screen Recording permission.
- Network use is limited to updates: checks contact GitHub for the feed, and downloads use GitHub release hosting. Sparkle’s optional system-profile reporting is disabled. Window titles, desktop names, and layout files are not sent with update checks.

The screenshot uses the real panel with fictional fixture data; the GIF and MP4 are illustrated demos generated offscreen from fictional content. [Download the MP4 demo](docs/media/panes-demo.mp4) or [reproduce the media](docs/releasing.md#sample-only-media).

## Compatibility and limitations

- **macOS version:** the deployment target is macOS 14, but current native validation is on macOS 26.6.2. That is not a claim that all functionality has been validated on every OS release.
- **Moving windows between desktops:** background window transfers use private macOS interfaces and are supported more narrowly; automatic routing refuses unsupported transfers.
- **Other apps:** apps can enforce minimum window sizes or reject Accessibility actions.
- **Displays:** multiple-monitor reconnects and identical-monitor arrangements still need broader physical testing.
- **Restoring layouts:** does not recreate closed documents or browser tabs.

## Build from source

Install Xcode’s command-line tools on an Apple Silicon Mac, then:

```sh
git clone https://github.com/Kipung/DeskNames.git
cd DeskNames
./build.sh
open build/DeskNames.app
```

The build script downloads a pinned, checksum-verified Sparkle framework and compiles the native Swift/AppKit/SwiftUI app. Local builds are ad-hoc signed by default. [Persistent development signing](docs/development-signing.md) is optional.

Run the self-test:

```sh
build/DeskNames.app/Contents/MacOS/DeskNames --self-test
```

The movement, pane, and layout session tests create disposable native windows and may briefly affect the display. See [validation notes](docs/validation.md) and [the contributor guide](CONTRIBUTING.md).

## Documentation

[Full user guide](README.txt) · [0.6.0 validation report](docs/release-0.6.0-validation.md) · [Architecture](docs/architecture.md) · [Release process](docs/releasing.md) · [Project context](PROJECT_CONTEXT.md)

## License

[MIT](LICENSE). Native bridge attribution for ferry and yabai, and Sparkle’s license, are preserved in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and the app bundle.
