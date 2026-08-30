# NI Package Manager

Catalog key: `NIPackageManager`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 400 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
LabVIEW-Feed\NIPackageManager25.5.0_online.exe
```

Arguments:

```
--quiet --accept-eulas --prevent-reboot
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\National Instruments\NI Package Manager`
* `C:\Program Files (x86)\National Instruments\NI Package Manager`

Fallback search: if none of the paths hit, Program Files is searched recursively for `nipkg.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-04 - no download was needed. The installer already ships inside the LabVIEW-Feed payload as its bootstrap stub, and install-labview.bat invokes this exact file with these exact arguments, so both the path and the silent switches are field-proven. (An identical copy sits in Labview-Install\; the LabVIEW-Feed one is used because that folder is what install.offload copies to the target.) Sheet asks 25.5.1, this is 25.5.0. WARNING: this is NI's ONLINE installer - it needs internet at install time, as install-labview.bat says in its own error text. A fully offline 249A build still needs the offline NIPM package from ni.com.

**detect note**

> The first path is FIELD-VERIFIED, not a guess: install-labview.bat gates its whole run on "C:\Program Files\National Instruments\NI Package Manager\nipkg.exe". searchExe uses nipkg.exe for the same reason - it is the binary known to exist there. NIPackageManager.exe (the GUI) ships alongside it.
