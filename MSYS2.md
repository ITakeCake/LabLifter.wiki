# MSYS2

Catalog key: `MSYS2`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 700 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
MSYS2\msys2-x86_64-20260611.exe
```

Arguments:

```
install --confirm-command --root C:/msys64
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\msys64`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> 0-click. MSYS2's own installer silent syntax; installs to a fixed C:\msys64 (detection matches that folder). NOTE 2026-07-27: 'install --confirm-command --root ...' IS the Qt-installer-framework HEADLESS form - --confirm-command auto-accepts, so this runs unattended despite not carrying a /S-style switch. Do not 'fix' it by adding silent switches.
