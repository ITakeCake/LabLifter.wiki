# BLED112 USB Driver (Silicon Labs)

Catalog key: `BLED112Driver`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Driver Install (pnputil) |
| Install method | `exe` |
| Version | 1.2.0 (2013 signed pkg) |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 10 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\BLED112\Install-BLED112.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Silicon Labs\BLED112`
* `C:\Program Files\Silicon Labs\BLED112`

Fallback search: if none of the paths hit, Program Files is searched recursively for `usbserial.inf`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-05 from BLED112_Signed_Win_Drv.zip (Silicon Labs/Bluegiga): raw dfu.inf + usbserial.inf with x86/amd64 coinstallers, no vendor setup exe exists. The bat stages both INFs with pnputil /add-driver /install so the dongle binds on first plug-in.

**detect note**

> A signed DRIVER package, not an app: the real install lives in the Windows driver store, which this engine has no detect method for. Install-BLED112.bat therefore copies the driver folder to this path as a deliberate breadcrumb after a successful pnputil run - the folder check detects the breadcrumb. searchExe is usbserial.inf, one of the two INFs actually in the package (there is no bled112.inf).
