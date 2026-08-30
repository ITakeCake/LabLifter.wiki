# Logisim Evolution

Catalog key: `Logisim`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 200 MB |
| First launch tracked | yes |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
LogisimEvolution\logisim-evolution-4.1.0-amd64.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1 JP_INSTALL_DESKTOP_SHORTCUT=0
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\logisim-evolution\logisim-evolution.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `logisim-evolution.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* The application is opened automatically for a visual check, with no confirmation dialog and no amber gate.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**askAfterOpen note**

> DEMOTED 2026-07-29: opens after install for a visual 'yep that worked', but NO confirmation dialog and NO yellow gate - the card goes straight green. Reason: the confirm prompt existed for classic/'normie' Logisim, which needed a first-run step; Logisim Evolution does not need any updates on launch. needsOpen stays TRUE because that is what triggers the auto-open; askAfterOpen:false is what removes the dialog.

**openPrompt retired**

> Did you open Logisim Evolution and confirm it launches and works?

**install note**

> SWITCHED to Logisim Evolution 4.1.0 per ECE (2026-07-23), replacing classic 2.7.1. jpackage MSI - BUNDLES its own Java runtime, so NO Java dependency (the Java32 card classic needed was removed; OpenJDK stays as its own ECE-list card). LIVE-TESTED 2026-07-23: silent install exit 0, lands at C:\Program Files\logisim-evolution\logisim-evolution.exe (matches detect path), launches and runs. ALLUSERS=1 = machine-wide. The MSI creates an all-users PUBLIC-DESKTOP shortcut (logisim-evolution.lnk) on its own - our shortcut engine detects it by name+target match and won't duplicate it (JP_INSTALL_DESKTOP_SHORTCUT=0 is passed but jpackage still makes the public one; harmless, and the outcome is exactly the desired single Public-Desktop icon). Launcher is a normal exe (not launch4j) - no launchViaJava needed. NOTE: NOT Authenticode-signed (open-source, official logisim-evolution GitHub release v4.1.0) - the only unsigned installer on the drive; silent MSI install bypasses SmartScreen.
