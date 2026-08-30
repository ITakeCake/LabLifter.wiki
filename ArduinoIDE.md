# Arduino IDE

Catalog key: `ArduinoIDE`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 560 MB |
| First launch tracked | yes |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Arduino IDE
```

Deployed to: `C:\Program Files\Arduino IDE`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Arduino IDE\Arduino IDE.exe`
* `C:\Program Files (x86)\Arduino IDE\Arduino IDE.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Arduino IDE.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Did you open Arduino IDE and let it finish downloading its board dependencies/cores? (needs internet)

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> expectedSizeMB added 2026-07-27 (560 MB): the card had none, so its progress bar ran indeterminate instead of showing real percent. Payload measures 527 MB and this is a straight copy install, so consumed size is about the same.
