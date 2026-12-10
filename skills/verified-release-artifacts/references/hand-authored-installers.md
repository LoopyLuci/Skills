# Hand-authored installers (no bundler available)

When the usual bundler is gone (e.g. a Tauri app replaced by a native binary, so
`cargo tauri build` no longer exists), author the NSIS and WiX definitions by hand
in the repo (e.g. `scripts/installer/`) so installers are reproducible from source.
Tooling is often already cached on a dev host from the old bundler: makensis under
`%LOCALAPPDATA%\tauri\NSIS\makensis.exe` and WiX v3 `candle.exe`/`light.exe` under
`%LOCALAPPDATA%\tauri\WixTools314\` on Windows.

## NSIS (per-user, no elevation)

- `RequestExecutionLevel user`, `InstallDir "$LOCALAPPDATA\Programs\<App>"` to
  match the deploy-script layout; parameterize inputs with `!define SRCDIR` /
  `!define OUTFILE` and pass `/D<NAME>=<value>` on the makensis command line
  (absolute paths — the script may be invoked from any cwd).
- Sections: `File` each exe to `$INSTDIR`, `WriteUninstaller`, Start Menu
  shortcuts, HKCU `...\Uninstall\<App>` registry entry (DisplayName,
  DisplayVersion, Publisher, InstallLocation, UninstallString,
  QuietUninstallString) plus the app's own HKCU settings key. Uninstall deletes
  the exes/shortcuts/registry and `RMDir $INSTDIR` (non-recursive — never wipe a
  directory that may hold user data).
- Test silently into a scratch dir: `setup.exe /S /D=<scratch>` (the `/D` value
  must be last and unquoted when the path has no spaces). Verify the payload
  files, launch the installed GUI (title + responding), run the scratch
  uninstaller `/S`, verify removal. Never test-install over a live install dir
  a running service/gui is executing from.

## MSI with WiX v3

- `Media` attribute is `Cabinet` (not `CabinetTemplate` — that's v4+), and
  `EmbedCab="yes"` requires it.
- Every `File/@Id` must be a legal identifier (letters/digits/underscore/period,
  starting with a letter or underscore) — a filename with a hyphen is illegal as
  an Id; use e.g. `gui_exe` for the Id and keep the real name in `Name`.
- Per-user installs (LocalAppDataFolder tree) trip ICE validation:
  - ICE38: components with no file KeyPath need an HKCU `RegistryValue` with
    `KeyPath="yes"` (a cleanup component carrying only RemoveFile elements has
    no KeyPath by default and fails).
  - ICE64: per-user directories need uninstall cleanup entries — `RemoveFile`
    (`Name="*"` for the install dir) and `RemoveFolder` (the v3 element name;
    `RemoveDirectory` is v4).
  - If ICE91/ICE64 still fire for per-user dirs, build with `light.exe -sval`
    (suppress validation) rather than contorting the package — then prove the
    package by administrative extraction, below.
- Keep `UpgradeCode` and per-component GUIDs stable in the committed `.wxs`
  across releases; only `Product/@Id="*"` (per-build product code) may churn.
- Verify without elevation: `msiexec /a <msi> /qn TARGETDIR=<scratch>` (exit 0),
  then launch the extracted exe and check title/responding. Report that as
  payload-verified, never as a registered install/uninstall test.

## Release hygiene for hand-built installers

- Build installers only after the final release build, from the same
  `target/release` exes that go into the portable zip — then hash all assets and
  compare payload hashes across zip/installers (a mismatch means the bundles
  were packaged from different source states).
- Record size + sha256 for every asset and download them back from the release
  to verify (see SKILL.md). State plainly in the release notes which installers
  were install-tested vs only extraction-tested.
