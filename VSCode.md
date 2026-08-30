# Visual Studio Code

Catalog key: `VSCode`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 500 MB |
| Required by | [VSCodeExtensions](VSCodeExtensions) |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
VSCode\VSCodeSetup-x64-1.128.1.exe
```

Arguments:

```
/VERYSILENT /NORESTART /MERGETASKS=!runcode,desktopicon
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Microsoft VS Code\Code.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Code.exe`.

A fallback hit only counts if its full path matches `(?i)\\Microsoft VS Code\\`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> 0-click (Inno Setup). SYSTEM installer: installs to C:\Program Files for ALL users. desktopicon task puts the shortcut on the Public Desktop (admin install => common desktop); the tool's own shortcut step then verifies/replaces it. !runcode stops it launching after install.
