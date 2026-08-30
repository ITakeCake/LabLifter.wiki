# FinchTV

Catalog key: `FinchTV`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 30 MB |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\FinchTV\Installer.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Geospiza\FinchTV`
* `C:\Program Files\Geospiza\FinchTV`

Fallback search: if none of the paths hit, Program Files is searched recursively for `FinchTV.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff\FinchTV_1_4_0'. DELIBERATELY BYPASSES Setup.Exe. That Setup.Exe is a 113 KB MSILoader stub dated 2006 whose Setup.Ini reads only 'MSIFileName=Installer.msi' - its sole job is installing Windows Installer on 95/98/NT first, which is dead weight on Windows 11. The MSI is authoritative: its own property table reads ProductName=FinchTV, ProductVersion=1.4.0, Manufacturer=Geospiza, which is exactly the version the packages sheet asks for. Installing the MSI directly is both silent and simpler than the vendor's own INSTALL.txt, which just says to double-click Setup.Exe.
