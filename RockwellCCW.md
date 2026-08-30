# Rockwell CCW

Catalog key: `RockwellCCW`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent DVD (verify 1st run) |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 8000 MB |
| Requires first | [DotNet35](DotNet35), [VSIsoShell2015](VSIsoShell2015) |
| Offload to local disk | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Rockwell Automation (CCW)\22.00.00-CCW-INT-Std-DVD\setup.exe
```

Arguments:

```
/Q /IAcceptAllLicenseTerms
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Rockwell Automation\Connected Components Workbench\CCW.Shell.exe`
* `C:\Program Files\Rockwell Automation\Connected Components Workbench\CCW.Shell.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `CCW.Shell.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install arguments note**

> SILENT ATTEMPT 2026-08-12 ('lets attempt silent installing ccw'). Rockwell unified-installer switches: /Q = fully silent, /IAcceptAllLicenseTerms required with it. Deliberately NO /AutoRestart - LabDeploy owns reboots; a 3010 exit is already treated as success-needs-reboot by the install pipe. FIRST RUN MUST BE WATCHED: if the wizard appears anyway the switch is wrong for this DVD - click it through (install still lands), then revert arguments to "" and restore the old methodLabel.

**install requires note**

> CCW needs .NET Framework 3.5 AND the VS2015 Isolated Shell. Both are installed first by the dependency chain (one-shot guard E67 each). VSIsoShell2015 was split out on 2026-07-28: inside CCW's own chain that product is Required+Critical, so its failure aborted all 18 remaining products and left no recoverable error code.

**install reboot note**

> DELETED 2026-07-29 ('delete the fuck out of this gate'). This card used to carry blockOnPendingReboot:true, which SKIPPED the install whenever Windows owed a restart. It was speculation from 07-28 when we had three theories for CCW's failures; the real cause was OUR VSIsoShell2015 detect path pointing at files the bundle never copies. The shell installed cleanly every time. The gate never caught anything and blocked CCW on -04, -05 and -08 (twice) in one afternoon, because a freshly imaged machine nearly always owes Windows Update a reboot. Installing with updates pending is normal. The reboot state is still logged (install.pending_reboot_noted) purely as context if something else fails. E73 is retired. Do NOT re-add this without a machine that provably fails ONLY because of a pending reboot.

**install note**

> WAS 'Interactive (8 GB wizard)' with a 'no reliable silent mode' claim - that predates finding the Rockwell unified-installer framework strings in Setup.exe (IRockwellSetup.dll, /Q, /QS, AutoRestart). Silent is now attempted per the arguments note; methodLabel no longer says 'interactive' so the batch ranks it with the silent installs (rank 0) instead of the wizard slot (rank 20). Confidence tier: QuantStudio/SpectroFlo - mechanically correct, one supervised field run pending.

**install offload note**

> ADDED 2026-08-12 (to speed CCW up): the installer reads its 4.3 GB DVD image with random I/O, which crawls on a USB stick. Offload copies the whole 'Rockwell Automation (CCW)' folder to local disk first (~1 min sequential read) and the install runs from there. ENG-only card, so the shared sci/vep installer freeze does not apply.
