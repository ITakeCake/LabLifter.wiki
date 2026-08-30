# MATLAB + Simulink Arduino Support

Catalog key: `MatlabArduino`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent (mpm) |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 1200 MB |
| Requires first | [MATLAB](MATLAB) |
| Install order override | 100 |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
MatlabImage\install-arduino-support.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\ProgramData\MATLAB\SupportPackages\*\toolbox\target\supportpackages\arduinobase`
* `C:\ProgramData\MATLAB\SupportPackages\*\toolbox\target\supportpackages\arduinotarget`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install installOrder note**

> ALWAYS dead last (2026-07-29) - these are add-ons to MATLAB(90), so running immediately after it means the `requires: MATLAB` chain is already satisfied and nothing ever gets re-queued.

**install note**

> AUTOMATES what used to be manual: open MATLAB -> Add-On Explorer -> SIGN IN to a MathWorks account -> tick two boxes. The Add-On Explorer route REQUIRES an interactive login, which is exactly why it could never be scripted. MathWorks' own CLI installer (mpm.exe, 78.7 MB, Authenticode-signed by The MathWorks, shipped in MatlabImage\) needs no account. SEPARATE CARD ON PURPOSE (2026-07-28): the MATLAB card is untouched, a failure here is retryable in seconds instead of re-running a 46-minute 30 GB install, and detection reports Arduino support independently. requires:MATLAB installs MATLAB first if missing; installLast keeps it after MATLAB in a batch. TWO BUGS FOUND AND FIXED IN BENCH TESTING 2026-07-28 - both would have failed on the FIRST attempt on every machine: (1) --release is MANDATORY; without it mpm exits instantly with 'Error: Option --release is required but missing.' The batch now derives the release from the MATLAB folder name so a version bump cannot break it. (2) If --matlabroot does not point at a REAL MATLAB, mpm concludes MATLAB is missing and installs THE ENTIRE PRODUCT - a test against an empty folder pulled 5.8 GB / 153,450 files before being killed. The batch now refuses to call mpm unless <matlabroot>in\matlab.exe exists (exit 33). Guards tested: 30=mpm missing, 31=no MATLAB, 33=MATLAB folder without matlab.exe, 32=mpm reported success but a package is absent. expectedSizeMB 1200 is an ESTIMATE - the real figure needs a first run; read diskDeltaMB from the install.process_exited log event and correct it.

**detect note**

> UNVERIFIED PATHS - confirm on the first real run. mpm installs support packages under C:\ProgramData\MATLAB\SupportPackages\<release>\ by default; the arduinobase folder is the MATLAB package and arduinotarget the Simulink one. Wildcarded on the release so a MATLAB upgrade does not silently break detection (the hardcoded-Python-path lesson). The batch also runs "mpm list" and greps for Arduino as an independent check, logged to the drive.
