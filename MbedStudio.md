# Mbed Studio

Catalog key: `MbedStudio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 2000 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
MbedStudio\MbedStudio-1.5.0.exe
```

Arguments:

```
/S
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Arm\Mbed Studio\MbedStudio.exe`
* `C:\Program Files (x86)\Arm\Mbed Studio\MbedStudio.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `MbedStudio.exe`.
