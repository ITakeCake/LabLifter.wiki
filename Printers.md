# SCI Laptop Printers

Catalog key: `Printers`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 1 MB |
| Install order override | 95 |
| First launch tracked | yes |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\printer\Install-Printers.bat
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\Add Printers - SCI Laptops.bat`

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Open Settings > Bluetooth & devices > Printers & scanners and confirm the room's printers are listed. Expected for SCI 1 111: SCI 112, SCI 2 347 and SCI 2 345.
If they are MISSING, that is usually the print server being unreachable from the imaging bench rather than a bad script - re-run this card once the laptop is on the room's network. The log (printers-<PC>.log on the drive) names exactly which queue failed.
Detection can only see the StartUp script, not the queues, so this answer is the only real confirmation.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> Adds printer connections and drops helper .bat files - there is no application to launch.

**install note**

> WHY THIS CARD EXISTS. Science\printer\ has been staged for some time with NO card pointing at it. The 10104 runbook (step 7) requires THREE things, and our payload only ever did the first:
>   7a run 'Add Printers - SCI Laptops' and confirm SCI 112, SCI 2 345 and SCI 2 347 all appear
>   7b place the script in the STARTUP folder
>   7c create a folder on the Public Desktop holding the individual per-printer .bat files
> Install-Printers.ps1 does all three and verifies each.

**install fixes a school script bug**

> THE SCHOOL'S OWN SCRIPT HAS NEVER WORKED, and this card exists partly to fix it. '3 Create Printer Shortcut - SCI Laptop.bat' (identical copies in postdeploy 10104 and 37345) contains:
>     SET scriptfilename = "Add Printers - SCI Laptops.bat"
>     copy "%~dp0\Printer\%scriptfilename%" "...\StartUp\%scriptfilename%"
> In cmd, 'SET name = value' with spaces around the = defines a variable literally named 'scriptfilename ' (trailing space). %scriptfilename% therefore expands to NOTHING and the copy degrades to copying a directory onto itself. The StartUp copy has silently done nothing every time it was run.
> WHY IT MATTERS: printui /in is PER USER. StartUp is the only thing that gives the printers to students who log in later. With that copy failing, only the imaging tech's profile ever had printers - which is a good candidate explanation for printers being a recurring complaint on these carts.

**install which printers**

> DATA-DRIVEN, see printers.json beside the script. The room is decoded from the HOSTNAME using LabDeploy's own grammar ([building 2d][room 3d]...), because the engine exports only LABDEPLOY_LOGDIR - a script has no other way to learn its room.
> IF THE HOSTNAME MATCHES NO SET THE SCRIPT DOES NOTHING AND SAYS SO. It deliberately does not fall back to a default, because THREE conflicting printer sets exist:
>   10104\printer\Add Printers - SCI Laptops.bat  -> papercut\sci112a, printbwc\sci2-347a, printbwc\sc2345a
>   37345\printer\Add Printers - SCI Laptops.bat  -> papercut\sci112a, printbwc\sc2345, papercut\sc2347a.example.edu
>   10106\Archives\printer\Add Printers - BIO310.bat -> papercut.example.edu\sci310a$, printbwc\sci1-312
> The first two SHARE A FILENAME and are NOT the same file. Guessing would give a room the wrong printers silently.

**install rooms open question**

> WIRED TO SCI1-111 ONLY. That is the single room whose printer set is documented in prose (its software.txt names the expected result), so it is the only set marked verified:true.
> STILL UNANSWERED, for the admin/faculty:
>   1. 10104 vs 37345 - same filename, different printers. Which is current?
>   2. The packages sheet says SCI 2 349 gets 'SCI 2 345 + SCI 2 247'. Note 247, not 347 - typo or a real fourth printer?
>   3. Does BIO-310 still apply? It sits under 10106\Archives\ and 10106's own software.txt does not mention printers at all.
> Adding a room once answered is a pure data edit in printers.json - no card or script change.

**install not deploying PRINTERS lnk**

> PRINTERS.lnk is staged but deliberately NOT deployed: it targets \\nasprod\labtechs\Postdeploy\10104\printer\PRINTERS, i.e. a share students cannot reach from a lab laptop. The runbook says to place the FILES on the Public Desktop, which the script does by copying the .bat files into C:\Users\Public\Desktop\PRINTERS. Same class of mistake as the ImageJ warning that shouts about pointing at NASPROD instead of C:.

**detect note**

> Detects the STARTUP SCRIPT, not the printers themselves, and that is deliberate. Printer connections made by printui /in are PER USER, so querying them from the imaging session would only ever describe the tech's own profile - it would read green on a machine where students get nothing. The StartUp script is the thing that makes printers appear for every future user, so its presence is the meaningful evidence.
> WHAT THIS CANNOT PROVE: that the print servers were actually reachable and the queues really connected. The imaging bench is often off the print VLAN. That is why the card is needsOpen - a human confirms the printers are listed.
