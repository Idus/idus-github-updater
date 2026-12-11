# Changelog

All notable changes to Idus GitHub Updater are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6] – 2026-12-11

### Added
- **Flatpak apps as manual entries.** Add `flatpak:<app id>` (e.g. `flatpak:gg.gameglass.hub` for
  GameGlass) in *Add repository…* or with `--add`. Check asks `flatpak remote-ls --updates`, Update
  runs `flatpak update -y --noninteractive <app id>` in the app's own installation; Update all
  includes them. No channel, format or archive for these rows, and the icon comes from Flatpak.
- **Close the app.** ⋯ › *Close the app…* asks a running app to quit (SIGTERM, like closing its
  window) and forces it after 10 seconds. Pressing *Update* on a running app now offers
  *Close and update* instead of failing with "close it first". CLI: `--close REPO`.

## [1.5.3] – 2026-11-19

### Added
- **Idus Button Box** in the list of Idus apps — Stream Deck keys as joystick buttons (a virtual
  button box). Installed and updated like the other OpenDeck plugins: the version is read from the
  plugin's `manifest.json`; quit OpenDeck from its tray icon and start it again after an update.

## [1.5.2] – 2026-11-17

### Fixed
- An app you added by hand before it became one of the Idus apps (like Idus SC Deck) now gets its
  real name and icon instead of the repository name and the owner's avatar.
- Icons are fetched again when their address changes, and refreshed daily (was every 30 days), so a
  new app icon shows up without clearing the cache.

## [1.5.1] – 2026-11-17

### Added
- **Idus Hamster Wheel** in the list of Idus apps — an OpenDeck key that keeps the computer awake
  while you are away. Installed and updated like Idus SC Deck: the version is read from the
  plugin's `manifest.json`; quit OpenDeck from its tray icon and start it again after an update.

## [1.5] – 2026-11-12

### Added
- **Your own order of the repositories.** Drag the nine dots on the left of a row up or down — an
  orange line shows where it lands, and the list scrolls when you hold it near the edge. Or use
  **⋯ › Move to top / Move to bottom**. The order is saved at once and kept; new Idus apps land
  after your other Idus apps. Settings › *Reset order* brings back the default.
- CLI: `--move REPO top|bottom|up|down|N` and `--reset-order`.
- **Idus SC Deck** in the list of Idus apps — Star Citizen keys for OpenDeck. The updater runs
  its installer and reads the installed version from the plugin's `manifest.json` in OpenDeck's
  plugin folder (native or Flatpak). Quit OpenDeck from its tray icon and start it again after
  an install or update. Uninstall removes the plugin folder; your key layout stays in OpenDeck.

### Changed
- `v1.1` and `v1.1.0` count as the same version when the installed version is matched to a release.

## [1.4.1] – 2026-11-06

### Fixed
- The app icon said "GutHub updater". It now says "GitHub updater" — same colour, size and place.

## [1.4] – 2026-11-06

### Changed
- New look, the same as Idus SC Toolbox (the Idus visual style):
  - Saira title with the icon beside it, and a clearer version line (larger, semi-bold, soft blue).
  - Group headings get an orange number ring ("1 · Repositories", "2 · Actions").
  - The check status is a pill: green when everything is up to date, amber when updates are
    waiting, grey when not checked yet or offline.
  - IBM Plex Sans for text and JetBrains Mono for versions and the log; the log sits in a framed box.
  - Buttons, check boxes and menus stay dark on every GTK theme (some themes painted them white).

### Added
- A big primary button top right: **⟳ CHECK NOW** when everything is up to date, **↑ UPDATE ALL**
  (with the number of updates) when updates are waiting.
- The installer downloads the three fonts to `~/.local/share/fonts/idus` when they are missing
  (no sudo, SIL Open Font License).

## [1.3] – 2026-10-14

### Added
- The repository name under each app (e.g. `storytold/photocraft`) is a link — click it to open
  the repository on GitHub in your browser. (⋯ › Open on GitHub still goes straight to the releases.)
- One-line install: `bash <(curl -fsSL …/releases/latest/download/install-idus-github-updater.sh)`.
  Run without the app next to it, the installer fetches the app and icon from the latest release.

## [1.2] – 2026-10-14

### Added
- Idus's own apps are default repositories at the top of the list: Idus GitHub Updater,
  Idus SC Toolbox, Idus Elgato Light and Idus HW-player (archive only — it runs on a Raspberry Pi).
- New format **Idus installer**: downloads the release's files, verifies them and runs the app's
  own `install-<app>.sh` as the user. The installed version is read from the app's `APP_VERSION`,
  so hand-installed copies are recognised. The updater can update itself (restart afterwards).
- Repositories that aren't on GitHub yet show "not on GitHub yet" instead of a warning on every check.

### Changed
- "Restore Craft Suite defaults" is now "Restore default repositories".

## [1.1] – 2026-10-14

### Changed
- Archive layout is now `<archive>/<App name>/<Linux|Windows|macOS>/<version>/` — no GitHub
  owner in the path, one folder per platform. v1.0 archives are moved automatically.
- Passwords: from the window and menu actions pacman runs through `sudo -A` with a graphical
  prompt (ksshaskpass), so several installs within sudo's memory window (~5 min) ask once.
  Falls back to pkexec (asks every time) without ksshaskpass, with sudo-rs or for non-sudoers.
- Archive sync no longer re-hashes archived files (size check); installs still verify SHA-256.

### Added
- Finds the same app installed another way: Flatpak (ArtCraft Launcher's way), pacman/AUR
  package or the owner of `/usr/bin/<app>`, loose AppImages, ArtCraft Launcher's sandbox —
  also next to an updater install ("⚠ two copies").
- ⋯ › Remove the other install… and `--remove-other REPO`.

### Fixed
- GTK warnings on KDE: "GtkGizmo (slider) reported min width -2" (Breeze scrollbars),
  "Use GtkSettings:gtk-interface-color-scheme instead" (GTK ≥ 4.20), and "Trying to measure
  GtkWindow …" when the window is shorter than its content (it now scrolls).

## [1.0] – 2026-10-14

First public release.

### Added
- Install and update apps published as GitHub releases, with the Craft App Suite
  (13 apps) as default repositories and any public repository addable by `owner/repo` or link.
- Two formats, chosen per app: a real pacman package built locally from the release tarball
  with makepkg (`igu-<name>`, dependencies worked out from the program's libraries), or an
  AppImage with menu entry and icon. Ready `.pkg.tar.zst` release files are installed directly.
- Channels per app: Stable, Latest (incl. alpha/beta/rc) and Pinned to one version.
- Offline archive: keeps the last N versions per app (default 3, 1–50 per app), always keeping
  the newest stable, a pinned and the installed version; prunes the rest. Optional extra
  formats: the other Linux format, Windows x64, macOS.
- Installs from the archive first, so archived versions install and roll back without a network.
- SHA-256 verification of every file against GitHub's asset digest, SHA256SUMS-style files
  and `<file>.sha256`; sources must agree. Resumable downloads.
- Update all: every pacman package in one `pacman -U` (one password prompt).
- Detects the same app installed outside the updater (AUR/pacman package, loose AppImage),
  and never replaces a running app.
- GTK4 window in the Idus style (same palette and layout as Idus SC Toolbox): filter,
  per-app rows, release notes, version picker, settings dialog, live log.
- CLI flags for every action (`--check`, `--list`, `--sync`, `--update-all`, `--install`,
  `--uninstall`, `--add`, `--remove`, `--offline`, `--notify`) and right-click menu actions.
- ETag-cached GitHub requests, clear rate-limit messages, optional GitHub token (mode 600).
- `install-idus-github-updater.sh`: self-contained folder in `~/.local/share`, menu entry
  with actions, dependency check.

### Notes
- The pacman format needs `base-devel`. Some AppImages need `fuse2`.
- Not affiliated with GitHub or the ArtCraft team.
