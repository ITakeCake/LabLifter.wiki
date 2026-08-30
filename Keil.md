# Keil MDK (uVision 5)

Catalog key: `Keil`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent Install |
| Install method | `exe` |
| Version | 5.41 |
| Installed version reported as | 5.40 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 3500 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Keil\install-keil.bat
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Keil_v5\UV4\UV4.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `UV4.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**versionLabel note**

> Evidence: payload on drive: MDK541.EXE. NOTE Keil versions the PACKAGE and the IDE differently: MDK-ARM 5.41 installs uVision V5.40.0.12, so UV4.exe legitimately reports 5.40 after a correct 5.41 install. installedVersionLabel records that, otherwise the version chip cried wolf with '[installed v5.40.0.12 - the drive has v5.41]' on a perfectly good install (reported in the field 2026-07-27, verified against UV4.exe on the bench).

**install note**

> Fully silent, ALL USERS, tested 2026-07-15: install-keil.bat runs MDK541.EXE --batch-install -PC:\Keil_v5 (machine-wide - the installer's own default is per-user AppData!), then PackUnzip installs the version-pinned STM32L4xx_DFP 2.6.1 pack into the shared pack root (RTEPATH=C:\Keil_v5\ARM\PACK). CMSIS + MDK-Middleware ship with MDK. ST-Link USB driver is the separate STLinkDriver card. See Keil\AFTER-INSTALL.txt
