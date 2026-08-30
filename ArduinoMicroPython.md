# Arduino Lab for MicroPython

Catalog key: `ArduinoMicroPython`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `path` |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
ArduinoMicroPython
```

Deployed to: `C:\Program Files\Arduino Lab for MicroPython`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Arduino Lab for MicroPython\Arduino Lab for MicroPython.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Arduino Lab for MicroPython.exe`.
