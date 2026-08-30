# SnapGene Viewer

Catalog key: `SnapGeneViewer`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 400 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\SnapGene-Viewer\snapgene_viewer_6.2.2_win.exe
```

Arguments:

```
/S /D=C:\Program Files\SnapGene Viewer
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\SnapGene Viewer`
* `C:\Program Files (x86)\SnapGene Viewer`

Fallback search: if none of the paths hit, Program Files is searched recursively for `SnapGene Viewer.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff'. Binary confirmed NSIS; /S and /D= are documented by SnapGene support (support.snapgene.com command-line installation article), so this is vendor-blessed, not inferred. /D= MUST be last on the line and unquoted - that is an NSIS rule, not a typo. Version verified 6.2.2.0 from the binary, matching the sheet. Source filename was 'snapgene_viewer_6.2.2_win (1).exe'; the ' (1)' browser-duplicate suffix was dropped on copy.
