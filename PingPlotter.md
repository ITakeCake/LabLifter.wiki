# PingPlotter

Catalog key: `PingPlotter`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 100 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
PingPlotter\pingplotter_install.exe
```

Arguments:

```
/S
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\PingPlotter\PingPlotter.exe`
* `C:\Program Files (x86)\Pingman Tools\PingPlotter 5\PingPlotter.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `PingPlotter.exe`.
