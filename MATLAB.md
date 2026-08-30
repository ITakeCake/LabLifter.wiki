# MATLAB

Catalog key: `MATLAB`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | GUI Image Install |
| Install method | `exe` |
| Version | R2026a |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 30000 MB |
| Required by | [MatlabArduino](MatlabArduino), [MatlabLabDefaults](MatlabLabDefaults) |
| Install order override | 90 |
| Offload to local disk | yes |
| First launch tracked | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
MatlabImage\install-matlab.bat
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\MATLAB\R2026a\bin\matlab.exe`
* `C:\Program Files\MATLAB\R2024a\bin\matlab.exe`
* `C:\Program Files\MATLAB\R2024b\bin\matlab.exe`
* `C:\Program Files\MATLAB\R2025a\bin\matlab.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `matlab.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* The application is opened automatically for a visual check, with no confirmation dialog and no amber gate.

## Shortcut

* Arguments: `-useStartupFolderPref`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutArgs note**

> PROVEN by launch-matrix on the master 2026-08-12: plain matlab.exe IGNORES the Initial-working-folder preference and starts in the inherited CWD (our shortcuts pointed that at matlabroot\bin). This documented switch makes the preference win for every launch method, which is what lets univ_lab_defaults v3's per-user matlab.workingfolder write (verified persisted, verified previously ignored) finally land students in %USERPROFILE%\MATLAB\Projects. Verify Shortcuts rebuilds any icon whose args differ, so already-imaged machines converge on their next shortcut sweep.

**askAfterOpen note**

> DEMOTED 2026-07-29: opens after install for a visual check, but NO confirmation dialog and NO yellow gate. Reason: the retired prompt told the tech to install Arduino support by hand via the Add-On Explorer (MathWorks login, tick two boxes) - the MatlabArduino card now does exactly that silently via mpm, and installOrder 100 runs it immediately after MATLAB (90). The prompt was asking for work the very next card already does. needsOpen stays TRUE because that is what triggers the auto-open; askAfterOpen:false removes the dialog.

**openPrompt retired**

> Did you open MATLAB and install Arduino support for BOTH MATLAB and Simulink via the Add-On Explorer? (needs MathWorks login)

**versionLabel note**

> Evidence: payload on drive: matlab_R2026a_Windows.zip

**install installOrder note**

> 2nd-to-last in every batch (2026-07-29). installOrder outranks installLast(10) and interactive(20), so MATLAB now runs AFTER the wizards: the tech clicks through everything human-gated while present, starts this, and leaves for good. Card order in rooms.json matches.

**install note**

> R2026a image, GUI mode on purpose: tech signs into the MathWorks account manually (no license server / no saved credentials). install-matlab.bat wraps the BLOCKING bin\win64\MathWorksProductInstaller.exe (never the root setup.exe - it detaches like Vivado's xsetup) and then deploys the UNIV ECE lab package (univ_lab\: fenced matlabrc block + univ_lab_defaults.m + sl_customization.m, authored by ECE IST, dry-run tested 2026-07-17). Moves userpath AND Simulink cache/codegen off the network-redirected Documents folder onto local disk for every user - fixes the field-test doc's Simulink C:\Windows crash at the root. Supersedes the older lab_startup startup.m approach. Offload still copies the image local first. See MatlabImage\univ_lab\README-MATLABRC.txt and LabDeploy\MATLAB-DEPLOY-NOTES.md.
