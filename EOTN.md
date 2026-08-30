# EOTN (SimCC / SimVC)

Catalog key: `EOTN`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 60 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\EOTN\EOTNsetup.exe
```

Arguments:

```
/VERYSILENT /NORESTART
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\EOTN`
* `C:\Program Files (x86)\EOTN`

Fallback search: if none of the paths hit, Program Files is searched recursively for `SimCC.exe`.
