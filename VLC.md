# VLC

Catalog key: `VLC`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | winget |
| Install method | `winget` |
| Version | 3.0.23 |
| Runs silently | yes |
| Detection method | `path` |

## Install

Installs from the winget catalog. Needs internet at install time.

| Setting | Value |
|---|---|
| Package id | `VideoLAN.VLC` |
| Silent | yes |
| Machine scope | yes |
| Accepts package agreements | yes |
| Accepts source agreements | yes |

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\VideoLAN\VLC\vlc.exe`
* `C:\Program Files\VideoLAN`

Fallback search: if none of the paths hit, Program Files is searched recursively for `vlc.exe`.

## Shortcut

* Target: `vlc.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Added 2026-08-26 by the winget adder (--exact always; stored switches mirror the capture-time checkboxes). Needs internet at install time. Uninstall string recorded: "C:\Program Files\VideoLAN\VLC\uninstall.exe"
