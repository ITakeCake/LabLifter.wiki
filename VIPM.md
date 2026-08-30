# VI Package Manager

Catalog key: `VIPM`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 22.0.2371 (VIPM 2022) |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 700 MB |
| Requires first | [LabVIEW](LabVIEW) |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\VIPM\vipm-22.0.2371-windows-setup.exe
```

Arguments:

```
/S
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\JKI\VI Package Manager\VI Package Manager.exe`
* `C:\Program Files\JKI\VI Package Manager\VI Package Manager.exe`
* `C:\Program Files (x86)\JKI\VI Package Manager\vipm.exe`
* `C:\Program Files\JKI\VI Package Manager\vipm.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-05. The sheet asked VIPM 2021 (21.1.2754); JKI's download page now serves VIPM 2022, and 249A is the IST-prefers-newest room. /S because the binary is NSIS (confirmed via strings: 'NSIS' x179) - mechanically correct for NSIS but NOT vendor-documented, same confidence tier as QuantStudio/SpectroFlo. Verify on the 10108 field test.

**detect note**

> FALSE-GREEN BUG FIXED 2026-08-06. This was method:folder on the two JKI\VI Package Manager paths. On this bench BOTH of those folders exist and BOTH ARE COMPLETELY EMPTY (0 items), and LabDeploy has never once run the VIPM installer here - so the card reported VIPM as INSTALLED on a machine that has no VIPM at all. Almost certainly the empty folders are left by the NI / LabVIEW installation. On a physics laptop that is a silent false pass.
> Now method:path so an actual executable must exist.
> THE EXE NAME IS A GUESS - VIPM has never successfully installed anywhere we can inspect, so both plausible names are listed. If 249A shows VIPM red after a real install, read the true exe name off the machine and correct these paths. A false RED is the right way to be wrong here.
