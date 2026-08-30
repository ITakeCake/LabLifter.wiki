# NI ELVIS

Catalog key: `NIELVIS`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Interactive (NI wizard) |
| Install method | `exe` |
| Runs silently | no, attended by design |
| Detection method | `folder` |
| Expected size on disk | 200 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
NI-ELVIS\Windows Installer\setup.exe
```

Post install step: `{'path': 'powershell.exe', 'arguments': '-NoProfile -ExecutionPolicy Bypass -File "{source}\\NI-ELVIS\\Create-ElvisShortcuts.ps1" -Quiet', 'label': 'ELVIS III instrument shortcuts', 'detect': ['C:\\Users\\Public\\Desktop\\NI ELVIS III Oscilloscope.lnk'], '_note': "NI ships NO shortcuts for the five Soft Front Panels - their intended flow is Measurements Live in a browser handing off to the Helper Service, which is useless when a student just needs an icon to click. This creates Public-Desktop AND Start Menu shortcuts for all five instruments once the wizard finishes. Idempotent - re-running skips shortcuts that already exist, and creates nothing for an instrument whose exe is absent. {source} resolves to this drive's LabDeploy-InstallerSources, so it works from any stick rather than a hard-coded bench path."}`

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\National Instruments\Shared\ELVIS III\Desktop SFPs`
* `C:\Program Files (x86)\National Instruments\Shared\ELVIS III`
* `C:\Program Files (x86)\National Instruments\Shared\ELVISmx`

Fallback search: if none of the paths hit, Program Files is searched recursively for `NI Academic Instrument Launcher.exe`.

## Human steps

* This installer is attended on purpose. The vendor has no working silent mode.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> GUI INSTALL ON PURPOSE (a deliberate call 2026-07-27). The silent flags '/q /AcceptLicenses yes /r:n' are the NI standard but were never verified for THIS 2019-era package, and setup.ini has MustAcceptLicenses=1 - a wrong silent switch on a classic NI installer fails quietly or hangs mid-batch. Running the wizard is the safe first move; once a tech confirms the flow, the silent flags can be restored and this label dropped. Payload verified 2026-07-27: 114 files / 156.3 MB, setup.exe Authenticode-signed by National Instruments Corporation, carrying ELVISIII_DesktopSFP (16.9 MB) + ELVISIII_HelperService (1.2 MB). expectedSizeMB corrected 800 -> 200: the real installed footprint is ~19 MB of SFPs plus shared runtimes, nowhere near 800.

**detect detect note**

> CORRECTED 2026-07-27 against a bench that genuinely HAS ELVIS III installed. Every old path matched NOTHING (it looked for '...\National Instruments\ELVIS III' without 'Shared', and for 'ELVISmx Instrument Launcher.exe' which does not exist anywhere), so the card reported NOT INSTALLED on a machine where ELVIS III was fully present - that would have triggered a needless 800 MB reinstall on every lab PC. Verified real layout: the standalone NI-ELVIS installer puts the five Soft Front Panels under Shared\ELVIS III\Desktop SFPs (19.1 MB - Oscilloscope, Digital Multimeter, Function and Arbitrary Waveform Generator, Logic Analyzer and Pattern Generator, Variable Power Supply) plus Shared\ELVIS III\Helper Service\NI Academic Instrument Launcher.exe. ELVISmx kept last as a fallback for the older ELVIS II series.
