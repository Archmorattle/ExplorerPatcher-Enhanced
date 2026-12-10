# Contributing

New Windows builds are the recurring work; recovery-path reliability is the sacred one.

## New build support

1. Diff the changed symbols against `src/symbols/<build>.json`.
2. Keep the old file in place; add the new one, do not overwrite.
3. Test at least: taskbar, Start, Alt+Tab, tray, `/restore`, `/safe`.
4. Only then bump the supported-build list in the README.

## Code

1. Branch from `main`.
2. `msbuild ExplorerPatcher.sln /p:Configuration=Release /p:Platform=x64` clean.
3. One topic per PR. Settings UI changes need a screenshot and a preview check.
4. Preset schema changes must stay backward-compatible or bump the schema version.

## Non-negotiables

* `/restore` never depends on the settings app.
* Hand-edited INI keys are preserved even when unknown to the GUI.
* A preset apply always writes a known-good snapshot first.
* Nothing writes to `%ProgramData%` without documenting it.

## Commits

`hook: …` · `symbols: …` · `settings: …` · `preset: …` · `build: …`

## Licence

GPL-2.0.
