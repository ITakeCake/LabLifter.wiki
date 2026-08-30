# Vernier Graphical Analysis 6.3

Catalog key: `VernierGraphicalAnalysis63`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Version | 6.3.0-4396 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 400 MB |
| Desktop shortcut | Vernier Graphical Analysis, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Vernier-Graphical-Analysis\silent-msi\Install-VernierGA-6.3.0.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Vernier Software & Technology\Graphical Analysis`
* `C:\Program Files (x86)\Vernier Software & Technology\Graphical Analysis`
* `C:\Program Files\Vernier Graphical Analysis`
* `C:\Program Files (x86)\Vernier Graphical Analysis`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Graphical Analysis.exe`.

## Shortcut

* Desktop icon name: `Vernier Graphical Analysis`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutName note**

> Both GA cards deliberately use ONE icon name. They install to the same folder and are never in the same room profile, so a student sees the same icon whichever version the cart carries. In ALL-SCI, where both cards appear, they resolve to the same name and target - so the shortcut pass is idempotent rather than the two cards fighting over the desktop.

**install note**

> ADDED 2026-08-05 for SCI2 249A (physics), the one room flagged 'IST prefers most recent version installed where possible' - the sheet asked 6.0.0-3443, this is current-latest 6.3.0-4396 from Vernier's own IT 'Silent Installer' zip. Same EXEMSI-wrapper mechanics as the VernierSpectral card: MSI runs the wrapped NSIS exe with a fixed /S, elevated, after the bat installs the vc_redist.x86 prerequisite Vernier's readme requires.

**install two cards note**

> TWO GA CARDS EXIST ON PURPOSE: this one (6.3.0) for physics, VernierGraphicalAnalysis (5.11.0-2168) for the version-pinned chem/bio rooms. Both versions install to the same folder, so folder-detect cannot tell them apart: whichever card runs first on a machine satisfies the other's detect. Room profiles never contain both; ALL-SCI lists THIS card first deliberately, so an everything-laptop carries 6.3.0.

**detect note**

> Copied verbatim from the VernierGraphicalAnalysis (5.11) card - the 6.3.0 MSI is a wrapper around the same NSIS installer family, so it lands in the same folder shapes. VERIFY on the 10108 field test.
