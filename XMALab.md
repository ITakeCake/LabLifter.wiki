# XMALab

Catalog key: `XMALab`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 150 MB |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\XMA\XMALab_Setup-2.1.0.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\XMALab\XMALab.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `XMALab.exe`.
