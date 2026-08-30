# .NET Framework 3.5 (Windows Feature)

Catalog key: `DotNet35`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Windows Feature (DISM) |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 600 MB |
| Required by | [RockwellCCW](RockwellCCW) |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
DotNet35\install-dotnet35.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Windows\Microsoft.NET\Framework\v3.5`
* `C:\Windows\Microsoft.NET\Framework64\v3.5`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**note**

> Windows FEATURE (DISM), not an app. Exists as a card so RockwellCCW's dependency chain can auto-install it first. Not in any room list - All view only. Wrapper: offline payload\*.cab if present (WSUS-proof), else Windows Update.

**detect note**

> These folders exist only once the NetFx3 feature is enabled (verified absent-when-disabled on bench). Wrapper independently re-checks the registry before running, so a stale scan just makes DISM no-op.
