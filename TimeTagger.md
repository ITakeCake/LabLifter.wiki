# Swabian Time Tagger

Catalog key: `TimeTagger`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Version | 2.22.2 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 500 MB |
| Desktop shortcut | Time Tagger Lab, strict name checking |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\Time-Tagger\TimeTagger-2.22.2.msi
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Swabian Instruments\Time Tagger`
* `C:\Program Files (x86)\Swabian Instruments\Time Tagger`

Fallback search: if none of the paths hit, Program Files is searched recursively for `TimeTaggerLab.exe`.

## Shortcut

* Desktop icon name: `Time Tagger Lab`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutName note**

> Matches the real application (TimeTaggerLab.exe, read from an admin image of the MSI) rather than the card title 'Swabian Time Tagger'.

**install note**

> STAGED 2026-08-05. Plain x64 MSI (ProductCode {C39A45EF-9AB5-42E2-BF06-63ADF002360B}), no arguments ON PURPOSE so the engine's default '/i "..." /qn /norestart' runs it - adding any argument would override that default (the Lt LabStation lesson). Version 2.22.2: the sheet's '1.0.25' was a copy-paste of the EDU-QOP1 row, and 249A is the IST-prefers-newest room.

**detect note**

> searchExe corrected 2026-08-05 from an msiexec /a admin-image of the real MSI: the app exe is Time Tagger Lab\TimeTaggerLab.exe under the Time Tagger folder - there is no TimeTagger.exe.
