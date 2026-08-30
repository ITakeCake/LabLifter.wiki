# JASP

Catalog key: `JASP`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 2500 MB |
| Install order override | 10 |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\JASP\JASP-0.18.3.0-Windows.msi
```

Arguments:

```
/i "{file}" /qn ALLUSERS=1 /norestart
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\JASP\JASP.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `JASP.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install installOrder note**

> START EARLY, ON THE RUNBOOK'S INSTRUCTION. postdeploy 10104 software.txt step 3 says of JASP: 'start this early, it'll take a while', and 10106's says 'Start JASP first, it takes the longest'. At 2500 MB expected it is comfortably the largest science payload, so front-loading it lets the long pole run while smaller cards finish. installOrder 10 puts it ahead of everything else (MATLAB is 90, the config/shortcut cards are 95, MatlabArduino 100).
> 10106 adds a constraint worth knowing if this is ever parallelised: 'Application & Windows Installer files can be run simultaneously, but only one at a time' - i.e. one MSI at a time, which Windows Installer enforces anyway via the 1618 'another installation in progress' error.

**install note**

> Arguments corrected 2026-07-27 to match last year's field-proven SCI-1 switches. card had NO arguments, so this 927 MB MSI would have opened a WIZARD in the middle of an unattended batch. Last year ran it /qn ALLUSERS=1 /norestart.
