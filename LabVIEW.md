# NI LabVIEW 2021 SP1 (32-bit) + ELVIS III

Catalog key: `LabVIEW`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Offline NIPM Install |
| Install method | `exe` |
| Version | 2021 SP1 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 15000 MB |
| Required by | [VIPM](VIPM) |
| Offload to local disk | yes |
| Desktop shortcut | LabVIEW 2021 SP1 (32-bit), strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
LabVIEW-Feed\install-labview.bat
```

Vendor updater quiet mode disables these scheduled tasks after install:

* `NIUpdateServiceCheckTask`
* `NIUpdateServiceStartupTask`
* `NI SSP Expiration Reminder`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\National Instruments\LabVIEW 2021\LabVIEW.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `LabVIEW.exe`.

A fallback hit only counts if its full path matches `LabVIEW 2021`.

## Shortcut

* Desktop icon name: `LabVIEW 2021 SP1 (32-bit)`

## Uninstall

Overrides the default registry uninstall. Opens `C:\Program Files\National Instruments\NI Package Manager\NIPackageManager.exe` and hands off to the technician, because this software hides itself from Programs and Features.

Message shown afterwards: NI hides LabVIEW from Windows Programs & Features, so it is removed through NI Package Manager.

NI Package Manager is opening now - find LabVIEW in the Installed list and remove it there, then click Refresh in the LabLifter.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**LICENSING FOUND**

> LICENSE SERVER, recovered 2026-08-06 from postdeploy 10107\Fall '25\Labview Install\Licensing Info.txt. LabVIEW licensing was previously undocumented anywhere in this project. Verbatim:
>     'After installing everything and it asks for how to license, click License Offline (or whatever)
>      Click the dropdown and select to license from a volume server
>      input this server & exactly this server:
>          labviewlm.example.edu:27003
>      It may prompt that the licensing failed but the error message will say that it installed fine - this is a known oddity. So long as LabView opens without prompting for the license, everything is good'
> TWO THINGS THAT MATTER FOR A TECH: the server string must be exact (host:port, port 27003), and a 'licensing failed' dialog whose body says it installed fine is EXPECTED - do not retry or reinstall on the strength of it. Judge by whether LabVIEW opens without prompting.
> NOT AUTOMATED: this is a wizard step at the end of the NI install, not a switch. If it ever needs automating, NI volume licensing can normally be pre-seeded, but nobody has tried that here.

**shortcutName note**

> The DESKTOP ICON name, deliberately different from the card title (2026-07-29). The card keeps '+ ELVIS III' because there is no separate ELVIS app and the suffix answers 'where is ELVIS?' inside the tool; the desktop icon students see must read exactly the product name. Setting shortcutName also turns on STRICT naming for this card: Repair/Verify replaces any icon of ours that has the wrong name, wrong casing, or duplicates - so machines carrying last year's '+ ELVIS III' icon converge on the next Verify or LabVIEW install.

**quietTasks note**

> Scheduled tasks to DISABLE so this app's updater stops nagging. Declaring this array puts a 'Quiet Updater' button on the card (installed apps only) and is the ONLY thing that turns the feature on - the other 41 cards are untouched. NI case (2026-07-29): ~30 min after install, NI Update Service pops a window advertising 2 critical updates it cannot install (21.0 predates NI's move to .nipkg, so it just points at ni.com/r/nilmrn). It is NOT optional to install: the feed index lists ni-update-service under Depends: for both ni-visa-sysapi and ni-labview-2021-cdsim-module-shared-x86, and 'nipkg remove ni-update-service' refuses with "Package 'ni-visa (21.0.0.49308)' requires 'ni-update-service'" - removing it would cost VISA, i.e. ELVIS III. Disabling its two tasks keeps the dependency satisfied and kills the only trigger. Task names have NO SPACES - verified on the bench; NI's own KB writes them as 'NI Update Service Check Task', which matches nothing. install-labview.bat does the same thing at the end of every install; this button is the retrofit for machines that already had LabVIEW.

**versionLabel note**

> Evidence: verified installed: LabVIEW.exe file version 21.0.1f6 = 2021 SP1

**install note**

> ENABLED 2026-07-22. Fully offline: install-labview.bat registers the drive's LabVIEW-Feed (521 packages harvested from the validated bench machine, verified LabVIEW-2024-free) as a local NIPM feed, then runs ONE dependency-resolved nipkg transaction for the 135-package 2021-SP1-x86 + ELVIS III Toolkit + Measurements Live set. Requires NI Package Manager on the machine (lab machines have it; bat attempts online-stub bootstrap otherwise). CAVEATS: (1) runs in EVAL until activated - license via the lab IT leads per the campus runbook; (2) does NOT remove LabVIEW 2024 - pending lab tech blessing (nipkg remove commands proven on bench 2026-07-22); (3) driver stack vs real ELVIS III hardware still needs first field validation.

**detect requireAlso reverted**

> REVERTED 2026-07-28 at request. A detect.requireAlso gate was briefly added here pointing at ProjectTemplates\Source\NI ELVIS III, so the card would go amber ('INCOMPLETE - the ELVIS III toolkit is missing') if the toolkit marker was absent. Removed: LabVIEW.exe alone is once again sufficient for a green card, exactly as before. The requireAlso MECHANISM still exists in Deploy-LabGUI.ps1 and is inert unless a card declares it - nothing else uses it. Reinstate by restoring a requireAlso array here if the silent-partial-install case ever needs catching again.
