# R for Windows

Catalog key: `R`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 4.3.2 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 200 MB |
| Required by | [RStudio](RStudio) |
| Desktop shortcut | R 4.3.2, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\R-4.2.3-win\R-4.3.2-win.exe
```

Arguments:

```
/VERYSILENT /ALLUSERS /NORESTART
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\R`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Rgui.exe`.

A fallback hit only counts if its full path matches `(?i)\\R\\R-`.

## Shortcut

* Desktop icon name: `R 4.3.2`
* Target: `Rgui.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcut note**

> THE 'R432' MYSTERY, solved 2026-08-05. The 2025 biology runbook lists 'R432' among things that must end up on the public desktop, with no explanation. It is a desktop SHORTCUT, not a package: last year's staged folder contains 'R 4.2.3.lnk' -> C:\Program Files\R\R-4.2.3\bin\x64\Rgui.exe with argument --cd-to-userdocs, so R opens in the student's Documents instead of its install folder. shortcutName is set to 'R 4.3.2' to match the version now installed. KNOWN GAP: New-AppShortcut sets TargetPath but never Arguments, so the icon it creates will NOT carry --cd-to-userdocs. Cosmetic - R still runs - but if faculty care about the working directory this needs an engine-level shortcutArguments field.

**install note**

> Arguments corrected 2026-07-27 to match last year's field-proven SCI-1 switches. was missing /ALLUSERS, so R would install per-user instead of machine-wide (last year used /SILENT /ALLUSERS; /VERYSILENT is kept as the stronger silence).

**install paired card**

> PAIRED WITH R423 as of 2026-08-06. This card is 4.3.2 and belongs to SCI2-142/143/145 and SCI1-209; R423 is 4.2.3 and belongs to SCI1-310/311/316, per the packages sheet and the postdeploy folders (10103 ships R-4.3.2-win.exe, 10106 ships R-4.2.3-win.exe). Never wire both to one room - R installs side by side under C:\\Program Files\\R\\R-<version>\\ so a machine would end up with two. NOTE the payload folder is confusingly named R-4.2.3-win but holds BOTH exes.

**install version note**

> Bumped 4.2.3 -> 4.3.2 on 2026-08-05 from [Lab Manager]'s own USB. This is the one version bump that is BOTH newer and exactly what was asked: the packages sheet asks 4.3.2 for all three SCI2 bio rooms and her 'Progress checklist.docx' tracks a line item literally named 'R 4.3.2'. The 4.2.3 exe stays in the same folder as rollback. Folder path is deliberately the bare C:\Program Files\R with pathMustMatch doing the work, so the card detects whichever R-x.y.z subfolder exists.

**detect note**

> Rgui.exe is the icon users expect (R.exe is the console, Rscript.exe is batch). pathMustMatch keeps the recursive fallback from matching an unrelated Rgui.exe. Added 2026-07-27: the card previously had no shortcutTarget AND no searchExe, so the shortcut engine had nothing to aim at and no Public Desktop icon was created.
