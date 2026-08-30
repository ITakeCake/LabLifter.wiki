# Arduino App Lab

Catalog key: `AppLab`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 400 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
AppLab\ArduinoAppLab_0.9.0_Windows_x86-64_installer.exe
```

Arguments:

```
/S
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Arduino\Arduino App Lab\Arduino App Lab.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Arduino App Lab.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> NSIS installer, requireAdministrator manifest -> machine-wide. /S silent-install verified locally 2026-07-15; installs to C:\Program Files\Arduino\Arduino App Lab. Signed: Arduino SA.
