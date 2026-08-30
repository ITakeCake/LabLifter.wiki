# Raven Lite 2

Catalog key: `RavenLite`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Version | 2.0.5 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 500 MB |
| First launch tracked | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Raven-2.0\Install-RavenLite.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Raven Lite 2`
* `C:\Program Files\RavenLite-2.0.5`
* `C:\Program Files\Raven Lite 2.0`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Raven Lite.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Did you confirm Raven Lite opens and is registered? (the wrapper copies RavenLiteRegistration in, but verify it took)

## Shortcut

* Target: `Raven Lite.exe`
* Target is strictly checked. A shortcut pointing elsewhere is rebuilt.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcut bug note**

> FOUND AND FIXED 2026-08-18, verified live on DEV-DESKTOP. detect.searchExe was "RavenLite.exe" (no space); the real installed exe is "Raven Lite.exe" (WITH a space). Neither detect path matched the real install folder either - it is "C:\Program Files\Raven Lite 2" (no version suffix), confirmed from the machine's own uninstall registry entry (InstallLocation) AND a directory listing. Traced end to end: (1) detection survived only on Test-AppInstalled's Phase-1.5 uninstall-registry fallback, so the card looked fine; (2) Resolve-AppExePath's primary lookup (Get-ChildItem -Filter searchExe) always missed, so it fell through to its 'biggest .exe in the folder' heuristic, which picks RavenHelper.exe (6.08 MB) over the real app Raven Lite.exe (0.86 MB); (3) New-AppShortcut therefore pointed the Public Desktop icon at RavenHelper.exe. Clicking that icon runs Raven's licensing/companion helper rather than the application - which is almost certainly the report that 'the RavenLite card opens Raven Pro'. Both fields below are corrected from live evidence. Rooms sharing this card: SCI1-209, SCI1-212, SCI1-310, SCI1-311, SCI1-316.

**shortcut bug caveat**

> FRESH INSTALLS ONLY. Test-AppShortcut decides 'is this shortcut ours' by folder membership (does the .lnk target start with the install directory), not by exact filename - and RavenHelper.exe does live inside the correct folder. So a machine that already carries the RavenHelper-targeted icon still reports its shortcut as present and Repair will not replace it. Already-imaged Raven Lite machines need the desktop icon deleted once, then Refresh, to pick this up.

**shortcutTarget note**

> Raven Lite 2's folder contains TWO large exes: RavenHelper.exe (6.08 MB, the licensing/companion helper) and Raven Lite.exe (0.86 MB, the actual application). Resolve-AppExePath's last-resort heuristic is 'biggest .exe in the folder', which picks the helper - so naming the real exe here is what makes both the shortcut target and the strict check deterministic rather than size-dependent.

**shortcutTargetStrict note**

> Opts this card into the exact-exe shortcut check added to Test-AppShortcut 2026-08-18. Without it, folder membership alone counts as 'shortcut present', and the RavenHelper-targeted icon on already-imaged machines is blessed as correct - Verify Shortcuts said OK while the icon launched the wrong program. With it, Test-AppShortcut reports Present=False and Repair Shortcut / Verify Shortcuts replaces the icon with one aimed at Raven Lite.exe. Opt-in because eight other cards declare shortcutTarget and must keep their existing fuzzy behaviour.

**versionLabel note**

> Evidence: wrapper installs RavenLite-2.0.5-windows-installer.exe

**install note**

> Script installs Java 8 JRE silently, then Raven Lite unattended, then copies the registration file into the install folder Manual-step prompt restored 2026-07-27 from last year's SCI-1 runbook.
