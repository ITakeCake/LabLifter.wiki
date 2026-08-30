# Excel Data Analysis Add-Ons

Catalog key: `ExcelAnalysisToolPak`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `registry` |
| Expected size on disk | 1 MB |
| Install order override | 95 |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Excel-Analysis-ToolPak\Enable-AnalysisToolPak.bat
```

## Detection

Reads a registry value and compares it.

Registry key: `HKLM:\SOFTWARE\LabDeploy\ExcelAnalysisToolPak`

Registry value: `Configured`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> Enables two Excel add-ins - there is no separate application, the result is a 'Data Analysis' button on Excel's Data tab.

**install note**

> Enables Analysis ToolPak AND Analysis ToolPak - VBA. Source of truth is postdeploy\10103\Excel Data Analysis Add-Ons.pdf - an email from a Biological Sciences professor to the lab IT lead, 18 Apr 2023, subject 'a lab work request'. The steps: Options > Add-ins > Manage: Excel Add-ins > Go, tick BOTH Analysis boxes, OK, then confirm a 'Data Analysis' button appears under the Data tab.
> Her warning is the reason this is scripted rather than written as a checklist step: 'just highlighting the ones on the main add-in page doesn't seem to add them in'. Selecting the row is not the same as ticking the box in the Go dialog, and the difference is invisible until a student needs the tool mid-class.

**install per user trap**

> THE SAME TRAP AS THE PRINTERS CARD. Excel stores enabled add-ins under HKCU\Software\Microsoft\Office\<ver>\Excel\Options as OPEN / OPEN1. Ticking the boxes while imaging configures the IMAGING TECH's profile and nobody else - every student logs into a fresh profile with the ToolPak off, which looks exactly like the step was never done.
> So the script ALSO writes C:\Users\Default\NTUSER.DAT, the template Windows copies for each new profile. That needs administrator, which is why the .bat self-elevates. If only the current user succeeds, the script writes NO marker and the card stays red - which is the correct outcome, because the job is not done.

**install version independent**

> The Office version key and the Library\Analysis path are both DISCOVERED, not hardcoded - it globs Program Files for ANALYS32.XLL and picks the highest Office version key present. Verified on this bench: C:\Program Files\Microsoft Office\root\Office16\Library\Analysis, Office key 16.0. An Office upgrade therefore needs no card change.

**install rooms note**

> Wired to SCI1-209, 310, 311 and 316 from the packages sheet, which lists 'Excel with Data Analysis Add-Ons' for all four. NOTE A SOURCE CONFLICT: only 10103's runbook actually documents it (item 10, 'follow the PDF instructions'); 10106's software.txt does not mention Excel at all. Wiring all four anyway because the ToolPak is a harmless Excel feature toggle and the sheet is the broader source - but if a room turns out not to want it, removing it is a rooms.json edit.

**detect note**

> Detects a MACHINE-WIDE marker that the script writes LAST and ONLY after verifying both registry writes actually took. So a green card means verified, not attempted.
> WHY A MARKER RATHER THAN THE REAL KEY: the real setting lives in HKCU, which during imaging is the TECH's hive - reading it would report the tech's Excel, not the students'. The thing that actually matters (the Default profile template) lives in an unloaded hive that detection cannot read at all. The marker is the only honest machine-scoped evidence available.
