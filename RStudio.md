# RStudio

Catalog key: `RStudio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 2026.07.1+147 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 800 MB |
| Requires first | [R](R) |
| First launch tracked | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\RStudio\RStudio-2026.07.1-147.exe
```

Arguments:

```
/S /ALLUSERS
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\RStudio\rstudio.exe`
* `C:\Program Files\RStudio\bin\rstudio.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `rstudio.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Did you open RStudio and confirm it finds the R installation?

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Manual-step prompt restored 2026-07-27 from last year's SCI-1 runbook. Arguments corrected 2026-07-27 to match last year's field-proven SCI-1 switches. was '/S' only - missing /ALLUSERS, i.e. a per-user install.

**install version note**

> Bumped to 2026.07.1+147 on 2026-08-06. This is Posit's CURRENT stable release (published 2026-07-21), a patch over the 2026.07.0 we had staged. Version read from the binary, not the filename: FileVersion 2026.07.1.0, 395,807,664 bytes, Authenticode signature Valid and signed by 'Posit Software, PBC'. Note the download filename spells the build with a dash (RStudio-2026.07.1-147.exe) where the version uses a plus (2026.07.1+147). Both 2026.07.0 and the sheet-pinned 2023.03.0-386 stay in the same folder as rollback.
