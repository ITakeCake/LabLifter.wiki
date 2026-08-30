# ST-LINK Driver

Catalog key: `STLinkDriver`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Driver Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 50 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
en.stsw-link009\install_stlink_quiet.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Windows\System32\DriverStore\FileRepository\stlink_dbg_winusb.inf_*`
* `C:\Windows\System32\DriverStore\FileRepository\stlink_winusb.inf_*`
* `C:\Program Files\STMicroelectronics`
* `C:\Program Files (x86)\STMicroelectronics`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Driver package verified byte-identical between Keil MDK 5.41's bundled copy and ST's official en.stsw-link009. Wrapper bat uses PNPUTIL (not dpinst - DIFx fails on Windows 11 with 0xE0000242; fixed 2026-07-16 after lab E23). Do NOT plug a Nucleo board in before this driver is installed.

**detect note**

> Driver-store installs create no Program Files folder - detection checks the Windows driver store (wildcards OK, Test-Path handles them). Old STMicroelectronics paths kept for machines that got the driver via ST's full package.
