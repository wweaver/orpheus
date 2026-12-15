# Orpheus

Native macOS Pandora client built on [pianobar](https://github.com/promyloph/pianobar).
Spiritual successor to [Hermes](https://hermesapp.org/), which doesn't run on
modern macOS anymore.

- **Now playing** — album art, song / artist / album / station, transport,
  progress, and a volume slider, in a window that shrinks down to a transport strip.
- **Stations** — a sidebar on the right with a filter field (⌘F), plus create,
  rename, and delete.
- **Song actions** — thumbs up / down, tired of song, bookmark song or artist,
  create a station from the song or artist, and open it in Pandora.
- **History** — a drawer under the player listing recently played songs.
- **System integration** — menu-bar title and dropdown, a desktop widget in
  three sizes, Now Playing / media keys, song-change notifications, and global
  hotkeys.
- **Session handling** — resumes the last station on launch, pauses when the
  Mac sleeps or the screen locks, shows network and Pandora errors in a
  banner, and has an experimental pause-on-quit / resume-on-launch mode.

## Screenshots

The window progressively hides content as you shrink it, so it can sit anywhere
from a full now-playing card down to a small transport strip.

**Full** — album art, song, artist, album, station, transport, progress, and volume.

<img src="docs/screenshots/now-playing.png" alt="Full now-playing window with album art, song title, artist, album, station, transport controls, progress, volume slider, and a collapsed History drawer" width="320">

**Stations sidebar** — opens on the right, with a filter field and +/− to create
or delete stations.

<img src="docs/screenshots/sidebar.png" alt="Main window with the stations sidebar open on the right, showing a filter field and an alphabetical station list" width="540">

**History** — recently played songs, with how you rated each.

<img src="docs/screenshots/history.png" alt="Full window with the History drawer expanded below the player, listing four recent songs with rating icons" width="320">

**Condensed** — art and volume hide; song, artist, album, station, transport, and progress remain.

<img src="docs/screenshots/no-art.png" alt="Condensed window with album art hidden, showing song title, artist, album, station, transport controls, and progress" width="320">

**Minimal** — just the transport row and progress bar.

<img src="docs/screenshots/compact.png" alt="Minimal window showing only the transport controls, actions menu, and progress bar" width="320">

**Menu bar** — the current song as the menu-bar title, and a dropdown with
Show Orpheus, Preferences, play / pause, next, thumbs, and the full station list.

<img src="docs/screenshots/menu-bar.png" alt="Menu bar dropdown showing playback actions and a scrollable station list" width="220">

**Desktop widget** — small, medium, and large. Small puts the art edge to edge
with song, artist, play / pause, and skip on top; medium adds the station and
thumbs; large adds the album and tired of song.

<img src="docs/screenshots/widget-small.png" alt="Small desktop widget with album art filling the widget, song title and artist over it, play/pause and skip buttons, and a progress bar" width="164">
<img src="docs/screenshots/widget-medium.png" alt="Medium desktop widget showing album art, station, song, artist, progress, play/pause, skip, and thumbs buttons" width="344">

<img src="docs/screenshots/widget-large.png" alt="Large desktop widget showing station, large album art, song, artist, album, progress with times, play/pause, skip, thumbs, and tired-of-song buttons" width="344">

## Using it

- **Stations sidebar.** Toggle it with the sidebar button in the title bar; it
  opens on the right and the window grows to make room. Click a station to
  start it. Type in the filter field (or press ⌘F) to narrow a long list, and
  press Escape to clear it. Use **+** to create a station from a song or artist
  search. Use **−**, or right-click a station, to delete it; right-click also
  offers rename.
- **Song actions.** Thumbs up and down are in the transport row and stay
  filled once you've rated the song. The **⋯** menu next to them has Tired of
  Song, Bookmark Song / Artist, Create Station from Song / Artist, and Open in
  Pandora. The song title, artist, and album art are also links to Pandora.
- **History.** Click **History** under the player to expand the list of
  recently played songs. Right-click a song to open it in Pandora.
- **Volume.** The slider sets the Mac's output volume. It hides itself when
  the current output device has no adjustable volume.
- **Desktop widget.** Add "Now Playing" from Edit Widgets. All three sizes have
  play / pause and skip. Medium adds thumbs, and large adds tired of song.

## Keyboard shortcuts

In-app, under the **Controls** menu:

| Action | Shortcut |
| --- | --- |
| Play / Pause | ⌘⇧P |
| Next Song | ⌘⇧N |
| Thumbs Up / Down | ⌘⇧U / ⌘⇧D |
| Tired of Song | ⌘⇧T |
| Bookmark Song | ⌘⇧B |

The Controls menu also has Bookmark Artist and Create Station from Song /
Artist, which have no shortcuts. With the stations sidebar open, ⌘F jumps
to its filter field.

System-wide hotkeys (off by default) are bound in **Preferences → Hotkeys**:
click a shortcut, press the keys, include at least one modifier.

## Install (personal use)

```bash
git clone git@github.com:wweaver/orpheus.git
cd orpheus
brew install pianobar xcodegen
./scripts/make-signing-cert.sh   # once — see below
./scripts/install.sh
```

`scripts/make-signing-cert.sh` creates a self-signed code-signing certificate
in your login keychain. Without it the app is signed ad-hoc, which gives it a
designated requirement of a bare code hash that changes on every build — so
macOS treats each reinstall as a different app, the keychain stops handing over
your saved Pandora credentials, and you have to sign in again after every
install.

It's optional. The project signs ad-hoc by default, so a fresh clone builds
anywhere including straight from Xcode; `install.sh` uses the stable identity
only when the certificate exists. The trade-off is that binding credentials to
a stable identity also means anything running code as you could sign a bundle
claiming the same identifier and read the stored password without a prompt —
reasonable for a personal-use app, but skip the script if you'd rather not.

`scripts/install.sh` builds Release, drops `Orpheus.app` into `~/Applications/`,
and launches it. After that, find it via Spotlight (`⌘Space` → "Orpheus"),
the Dock, or Launchpad like any other Mac app.

To rebuild after pulling new code:

```bash
git pull
./scripts/install.sh
```

## Requirements

- macOS 13 Ventura or later (Intel or Apple Silicon).
- An active Pandora account.
- `pianobar` installed on the dev machine (`brew install pianobar`). Plan 3
  in `docs/superpowers/plans/` describes how to bundle it inside the `.app`
  for distribution; that work is parked because this is a personal-use build.

## Project layout

```
App/                    Xcode app target — SwiftUI views, menu bar, prefs.
Widget/                 WidgetKit extension — desktop widget, three sizes.
Shared/                 Snapshot + command types compiled into both targets.
Packages/PianobarCore/  Swift Package — all logic, full test suite.
scripts/                Build/install helpers (install.sh, make-icon.sh).
docs/superpowers/       Design spec, implementation plans, QA checklists.
```

### Desktop widget

Small, medium and large. Cover art, title, artist, station, progress, and
play/pause, skip and thumbs buttons — large adds the album line and "tired of
this song".

Two things about it are worth knowing before changing anything:

- **It is not backed by an App Group**, despite that being the obvious choice.
  Orpheus signs with an untrusted self-signed certificate and no Developer Team
  (see `scripts/make-signing-cert.sh`), so `secinitd` brings the extension's
  sandbox up as `signer:none` and never maps a group container — the path
  resolves, but every read off it is denied. Instead the app publishes to
  `~/Library/Application Support/PianobarGUI/Widget/` and the extension holds a
  read-only sandbox *temporary exception* for it, which is granted from the
  entitlement rather than the signing identity. `OrpheusShared.sharedDirectory`
  and `Widget/OrpheusWidget.entitlements` must agree on that path.

- **Buttons only work while Orpheus is running**, because pianobar is a child of
  the app. Presses travel back as distributed notifications, which a sandboxed
  extension is allowed to post; `WidgetBridge` turns them into `PianobarCtrl`
  calls. Quitting (and signing out) blanks the snapshot entirely, so the widget
  falls back to "Nothing playing" instead of advertising a song that stopped
  with the app and won't resume on the next launch. If the app dies without
  running its termination hook the stale snapshot survives, and the widget
  notices via `isLive()` — `appRunning`, plus a track that has outlived its own
  duration by more than the grace period — and hides the transport rather than
  dropping presses silently.

Entitlements are applied after the build by `scripts/sign-entitlements.sh`
(invoked from `install.sh`), not via `CODE_SIGN_ENTITLEMENTS` — declaring them
in the project makes Xcode's manual signing path demand a provisioning profile,
and therefore a Developer Team.

## Development

```bash
brew install xcodegen
xcodegen generate
cd Packages/PianobarCore && swift test     # 65 tests
open ../../PianobarGUI.xcodeproj           # to develop in Xcode
```

The Xcode project filename is still `PianobarGUI.xcodeproj` and a few
internal Swift types (`PianobarGUIApp`, the `PianobarCore` package) keep
the original working title — only externally visible identity (display
name, window title, menu items, install path) changed to Orpheus.

## Status

Plans 1 and 2 are complete; Plan 3 (packaging — bundle pianobar, sign,
notarize, DMG, Sparkle auto-update) is written but not executed because
distribution to other users would need an Apple Developer account.

Open `docs/superpowers/plans/` for implementation history.

## Why "Orpheus"?

Greek myth's legendary musician played the lyre, often loud enough to charm
trees and rivers. Same naming family as Hermes — fitting for the app filling
its shoes — and a music-flavored nod that doesn't trade on Pandora's brand.
