# Microsoft Visio (Microsoft 365)

Catalog key: `Visio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Licensed Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 2000 MB |
| Install order override | 96 |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Visio\setup.exe
```

Arguments:

```
/configure "{source}\Visio\Visio-Config.xml"
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Microsoft Office\root\Office16\VISIO.EXE`
* `C:\Program Files (x86)\Microsoft Office\root\Office16\VISIO.EXE`

Fallback search: if none of the paths hit, Program Files is searched recursively for `VISIO.EXE`.

A fallback hit only counts if its full path matches `(?i)\\Microsoft Office\\`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Office Deployment Tool. setup.exe /configure with the XML next to it; Visio\Visio-Config.xml carries the full explanation of every setting. Installed LAST (installOrder 92, just ahead of MATLAB's 90-100 band being unused in this room) because it is the slowest, the most network-dependent, and the only one that can fail for reasons the image cannot fix.

**install unresolved sku**

> ONE FIELD IN THE XML IS UNVERIFIED: the Product ID. It is set to VisioProRetail (Visio Plan 2, per-user Microsoft 365 assignment) because that is what the guide's own support link describes - but if UNIV licenses Visio through a CSU volume agreement it must be VisioProXVolume or VisioStdXVolume instead, and the wrong one either refuses to install or installs a Visio nobody can activate. Ask whoever owns the Microsoft 365 tenant before the first machine.

**install shared computer activation**

> Visio-Config.xml sets SharedComputerLicensing=1, and on a cart laptop that is not optional. Without it the FIRST student to open Visio burns one of their five personal device activations on a machine they will never see again, and every student after them is locked out. This is the difference between Visio working all semester and Visio working for one afternoon.

**install channel must match**

> Click-to-Run allows exactly ONE channel and ONE bitness per machine. The XML says Current / 64-bit, which matches a standard Microsoft 365 Apps image. If the 5105 image ships a different channel, setup.exe refuses and the card fails with a channel-mismatch error rather than anything obviously Visio-shaped - check HKLM\SOFTWARE\Microsoft\Office\ClickToRun\Configuration on machine 1 before blaming the card.

**install offline option**

> With no local payload, setup.exe streams 1-4 GB from Microsoft's CDN per machine. For a full cart, run `setup.exe /download Visio-Config.xml` once on the bench FROM INSIDE the Visio folder - it creates an Office\ subfolder next to setup.exe, and in /configure mode with SourcePath omitted the ODT uses that local folder first, falling back to the CDN only if it is absent. NO XML edit and no absolute path needed (stick drive letters vary, and nothing expands {source}-style placeholders inside the XML - only install.arguments gets that treatment). Same reasoning that moved PuTTY off winget. Confirm on machine 1: an offline install starts copying immediately instead of showing download progress.

**detect note**

> Click-to-Run puts every Office app under \root\Office16 regardless of the version's marketing name, so this path is stable across 2019/2021/2024/365. Detection proves Visio is INSTALLED; it cannot prove it is LICENSED - see the install note.
