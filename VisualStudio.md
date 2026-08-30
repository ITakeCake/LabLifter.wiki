# Visual Studio 2022

Catalog key: `VisualStudio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Image Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 5000 MB |
| Required by | [CLion](CLion) |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
VS_Layout\vs_setup.exe
```

Arguments:

```
--quiet --wait --norestart
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\devenv.exe`
* `C:\Program Files\Microsoft Visual Studio\2022\Professional\Common7\IDE\devenv.exe`
* `C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\devenv.exe`
* `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\IDE\devenv.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `devenv.exe`.
