# Vernier Graphical Analysis

Catalog key: `VernierGraphicalAnalysis`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 5.11.0-2168 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 400 MB |
| Desktop shortcut | Vernier Graphical Analysis, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Vernier-Graphical-Analysis\Vernier-Graphical-Analysis.exe
```

Arguments:

```
/allusers /S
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

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff'. NEEDED BY 6 ROOMS - the most-wanted card. A DIFFERENT product from Vernier Spectral Analysis, which is also staged. Arguments match the VernierSpectral card, whose /allusers /S is field-proven; the binary is confirmed NSIS (strings show 'Nullsoft Install'), which is what makes /S valid. CAVEAT ON VENDOR DOCS: Vernier's own TIL 4199 documents NO switches and directs IT to an MSI build we do not have - /allusers /S is community-documented and mechanically correct for NSIS, not vendor-blessed.

**install version gap**

> This copy is v5.11.0-2168 (read from the binary's ProductVersion, not the filename). That is EXACTLY what the sheet asks for chemistry (SCI1 111, SCI2 349). SCI2 249A asks v6.0.0-3443 and does not get it. Bio 310/311/316 ask for 'most recent', which this is not. Staged anyway because it closes chemistry outright and 5.11 beats nothing everywhere else.

**detect note**

> Paths mirror the VernierSpectral card's two shapes, which were field-corrected 2026-07-27. VERIFY on a real machine.
