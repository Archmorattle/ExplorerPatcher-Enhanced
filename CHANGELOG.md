# Changelog

All notable changes to **ExplorerPatcher — Enhanced**.
Format: Keep a Changelog · SemVer-ish (Windows build number + patch). Fork history starts at 26100.7.

## [Unreleased]

### Added

### Changed

### Fixed

## [26100.7] — 2026-12-02

### Added
- Settings app (WPF) over the same INI keys; live apply, live preview strip.
- Presets: full configurations as one JSON file, export / import, tray entry.
- Crash guard: three Explorer restarts in 10 min auto-reverts to the last known-good snapshot; two failed presets pin stock mode.
- `ep_setup.exe /safe` — next logon runs unpatched while the patch stays installed.
- Update channels: stable / preview / pinned build, with a compatibility signal on the settings page.

### Fixed
- Hand edits to the INI were ignored until restart.
- Per-monitor taskbar policy applied to the primary display only.
- Tray menu disappeared after an Explorer restart when the logon task was missing.

### Changed
- Installer is signed; first-run INI import backs up the upstream file.
- Settings app and hooks ship as separate binaries so a broken settings app cannot block `/restore`.

## Upstream baseline (inherited)

* 26100.6 — 2026-10-19 — 25H2 taskbar symbols.
* 26100.5 — 2026-08-30 — tray overflow handling.
