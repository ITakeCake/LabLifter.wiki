# Biology Public Desktop Folders

Catalog key: `BioFolders`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Config Copy |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `filematch` |
| Expected size on disk | 70 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\BioFolders-Desktop\deploy-biofolders.bat
```

## Detection

Byte compares a deployed file against the source payload, so an edited or stale copy reads as broken rather than installed.

Compared against payload: `Science\BioFolders-Desktop\payload`

Compared destinations:

* `C:\Users\Public\Desktop`

## Shortcut

* No desktop shortcut is created for this card.

## Uninstall

Overrides the default registry uninstall. Opens `C:\Users\Public\Desktop` and hands off to the technician, because this software hides itself from Programs and Features.

Message shown afterwards: The bio folders sit LOOSE on the shared desktop, so an automatic uninstall would have to delete from C:\Users\Public\Desktop itself - too dangerous to script. Explorer is opening there now: delete the 'A & P' and 'Bio-Mechanics' folders by hand, then click Refresh in the LabLifter.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> The card copies folders, not an application - there is no exe to point an icon at.

**install loose note**

> LOOSE LAYOUT (2026-08-13): 'A & P' and 'Bio-Mechanics' are copied DIRECTLY onto the public desktop - no BioFolders wrapper - [Lab Manager]'s 'Completed Desktop.PNG' layout wins after all; the wrapper reading of the READMEs is retired. The bat is additive (robocopy /E) and also DELETES an existing C:\Users\Public\Desktop\BioFolders wrapper so legacy machines converge on install. The other three folders from her USB ('Bio-477', 'hold', 'Lab_Courses 2') are NO LONGER DEPLOYED - archived in Science\BioFolders, which no card references.

**install history**

> Was method:copy of all five folders into a BioFolders wrapper. Changed to an exe bat 2026-08-13 because copy's default UNINSTALL deletes the card's destination recursively, and the loose layout's destination would have been the ENTIRE public desktop.

**install payload note**

> Payload originally staged 2026-08-05 from [Lab Manager]'s USB (her copy of \\NASPROD\Labtechs\Postdeploy\[Lab Manager] Laptops). The old DESTINATION CONFLICT note is resolved: her 'Completed Desktop.PNG' (loose folders, no wrapper) was the right reading, by design 2026-08-13.

**detect note**

> payload\ holds EXACTLY the two folders deployed loose onto the public desktop, so filematch answers 'would the deploy still change anything?'. A machine still carrying only the old BioFolders wrapper reads honestly red (the loose copies are absent) and installing migrates it. Over the 25MB hash cap, so it compares by size - fine for teaching files.
