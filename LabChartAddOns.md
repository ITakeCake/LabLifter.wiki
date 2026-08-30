# LabChart Add-Ons (Biology)

Catalog key: `LabChartAddOns`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 150 MB |
| Requires first | [LabChart](LabChart) |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\LabChart-AddOns\Install-LabChartAddOns.bat
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\ADInstruments\LabChart8\Extensions\Spirometry(8).CfwExt`
* `C:\Program Files\ADInstruments\LabChart8\Extensions\Spirometry(8).CfwExt`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> Extensions loaded by LabChart itself - there is no separate app to launch. The runbook's own bioaddons.cmd even deletes its launcher icon when it finishes.

**install note**

> Installs 16 of the 27 add-on MSIs - the exact same 16 the biology runbook's bioaddons.cmd installs. The other 11 ship in addons\ and are listed, commented out, at the top of the wrapper. Which extensions a teaching lab gets is a curriculum decision, so this deliberately does not expand the set. requires: LabChart because every add-on MSI declares HostName=LabChart and MinimumVersion 8.0.8 - installed without LabChart present they have nothing to attach to.

**install ping note**

> The original paced itself with 'ping -n 20 144.37.1.254' between every MSI - about 5 minutes of dead time, aimed at a campus gateway that does not answer off-network. The wrapper retries on exit code 1618 (another MSI transaction in progress) instead, which is what that sleep was actually working around.

**install not all produce extensions**

> VERIFIED ON THIS BENCH 2026-08-06 - do not 'fix' the count. The wrapper reported 'installed 16, failed 0' and 15 add-ons are registered in the Windows uninstall registry, but only NINE .CfwExt files appear in Extensions\ (AudioOutput, CardiacAxis, EventManager, FastResponseOutput, LCRemote, MPCalibration, Scheduler, Spirometry, Telegraph). That is EXPECTED: the others are device-support packages (Blood FlowMeter, Human NIBP, Kent, Oxford Optronix, Playback File, Wii Balance Board, DMTDeviceEnabler) which install hardware support rather than a LabChart extension. Only DMTDeviceEnabler is absent from the registry despite reporting OK - worth a glance if a DMT rig is ever used, irrelevant otherwise.

**detect note**

> FALSE-GREEN BUG FIXED 2026-08-06. This was method:folder pointing at ...\LabChart8\Extensions with searchExe 'Spirometry.adiext'. TWO faults:
>   1. LabChart CREATES the Extensions folder itself, so the folder exists on any machine with LabChart even if zero add-ons were installed - folder-detect is satisfied by LabChart alone and the card reads GREEN having done nothing.
>   2. The searchExe name was wrong anyway. Verified on disk, the real files are named like 'Spirometry(8).CfwExt' - extension .CfwExt (not .adiext) and a '(8)' suffix for LabChart 8.
> Now method:path against one specific extension file, so detection is true evidence that the add-on batch actually ran.
> WHY SPIROMETRY: it is one of the 16 the biology runbook installs, it produces a real .CfwExt (several add-ons do not - see _not_all_produce_extensions), and it is 1.4 MB so it cannot be confused with a stub.
