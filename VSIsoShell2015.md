# MS Visual Studio 2015 Shell (Isolated)

Catalog key: `VSIsoShell2015`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent (bootstrapper) |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 350 MB |
| Required by | [RockwellCCW](RockwellCCW) |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
VSIsoShell2015\install-vs-isoshell.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\CommonExtensions\Platform\Shell`
* `C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\ShellExtensions\AppEnvBaseConfig`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**note**

> Rockwell CCW's Required+Critical prerequisite, pulled out of the DVD chain into its own step. When it fails inside CCW's chain the WHOLE chain aborts and 18 products silently do not install - that is exactly what happened on 10101LAB34-01 and -02 on 2026-07-28, with no error code recoverable anywhere. Standalone it fails in ~2 min instead of mid-8GB-wizard, and writes a real log to the drive. Not in any room list - reached via RockwellCCW's requires chain.

**detect note**

> THIRD detection attempt, this time from FileCopy/ComponentRegister evidence in the bundle's own verbose MSI logs (2026-07-29, machine -02): the shell copies 23 files into CommonExtensions\Platform\Shell and registers BaseConfig.pkgdef inside ShellExtensions\AppEnvBaseConfig. Neither folder exists in base Windows. Guess #1 'VSIsoShell.exe' and guess #2 'appenv.exe'/'devenv.exe' were exes the bundle NEVER COPIES - appenv.exe hits in the logs were registry file-association VALUES naming an exe that the shell-BASED app (CCW itself) provides later. Each wrong guess = E24 -> E67 -> Rockwell blocked, even though the shell itself installed clean (Burn exit 0x0). If this ever fails again, run FIND-VSSHELL.bat from the stick root on the machine and read vsshell-scout-<machine>.txt.
