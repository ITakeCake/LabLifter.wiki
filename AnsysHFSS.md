# Ansys Electronics Desktop

Catalog key: `AnsysHFSS`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Image Install |
| Install method | `exe` |
| Version | 2025 R2 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 30000 MB |
| Offload to local disk | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Ansys\setup.exe
```

Arguments:

```
-silent -agree "yes"
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ANSYS Inc\v252\AnsysEM\ansysedtsv.exe`
* `C:\Program Files\ANSYS Inc\v252\AnsysEM\ansysedt.exe`
* `C:\Program Files\ANSYS Inc\v251\AnsysEM\ansysedtsv.exe`
* `C:\Program Files\ANSYS Inc\v252\AnsysEM\ansysedtng.exe`
* `C:\Program Files\ANSYS Inc\v251\AnsysEM\ansysedtng.exe`
* `C:\Program Files\ANSYS Inc\v241\AnsysEM\ansysedtng.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `ansysedtsv.exe`.

## Shortcut

* Target: `ansysedtsv.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcut note**

> ansysedtSV.exe = Student Version GUI - the thing users should launch. ansysedtNG.exe is the NON-GRAPHICAL engine: a shortcut to it launches an invisible process and 'nothing opens' (the exact symptom in the ECE field-test doc). GUI exes now lead detection; ng kept last for detection only.

**versionLabel note**

> Evidence: payload on drive: 252-1.dvd, builddate.txt "Unified Package Name: R252RC2P01" (R252 = 2025 R2)

**detect license note**

> Student edition license EXPIRES EVERY SUMMER (ECE doc) - 'doesn't open' in summer usually means the annual image/license refresh is due, not a broken install.
