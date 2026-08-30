# Quanser QUARC 2025

Catalog key: `QUARC`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 4000 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
QUANSER\QUARC Install\New License Install\Install-QUARC.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Quanser`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> PREREQS FIRST (install via LabDeploy): MATLAB (R2026a image) + Simulink/Simulink Coder/MATLAB Coder/Control System Toolbox, and Visual Studio w/ C++ workload. Install-QUARC.bat then silent-installs QUARC (WiX Burn /passive), auto-registers the .qlic license, and runs mex -setup. install_quarc.exe is a WEB installer - needs internet. FIRST-RUN: confirm /passive completes without a license prompt and the .qlic registers cleanly.

**install automation**

> install_quarc.exe confirmed WiX Burn: supports /quiet /passive /norestart /log /uninstall. License registers by launching the .qlic (Quanser FAQ). Reduces the ~20-click flow to near-zero once prereqs are present.
