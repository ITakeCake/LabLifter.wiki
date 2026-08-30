# Anaconda3 (Python distribution)

Catalog key: `Anaconda3`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 2026.07-1 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 5000 MB |
| Desktop shortcut | Anaconda3, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Anaconda3\Anaconda3-2026.07-1-Windows-x86_64.exe
```

Arguments:

```
/InstallationType=AllUsers /RegisterPython=1 /S /D=C:\ProgramData\Anaconda3
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\ProgramData\Anaconda3`
* `C:\Program Files\Anaconda3`

Fallback search: if none of the paths hit, Program Files is searched recursively for `python.exe`.

A fallback hit only counts if its full path matches `(?i)\\Anaconda3\\`.

## Shortcut

* Desktop icon name: `Anaconda3`
* Target: `Scripts\anaconda-navigator.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutTarget note**

> Added 2026-08-05. Without this the shortcut engine falls back to detect.searchExe, which is python.exe - so the Public Desktop icon would have launched a bare console REPL instead of Anaconda Navigator, the thing a student expects. detect.searchExe is deliberately left as python.exe because that is the right DETECTION probe (with pathMustMatch keeping it off the plain Python card); this only changes what the ICON points at. Resolve-AppExePath falls back to the old behaviour if Navigator is absent, so a build without it still gets an icon.

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff'. Filename version 2024.02-1 matches the sheet exactly. Binary confirmed NSIS; every switch here is vendor-documented (anaconda.com silent-mode install page), and Anaconda notes all arguments are CASE-SENSITIVE. /D= must be last and unquoted - an NSIS rule. AddToPath is deliberately absent: since 2024.02-1 Anaconda disables PATH injection for AllUsers installs over a security issue, so passing it would be ignored at best. 948 MB installer, ~5 GB installed - consider install.offload=true if a cart run drags.

**install version note**

> Bumped to 2026.07-1 on 2026-08-05: Anaconda3 is only in SCI2 249A (physics), the room flagged 'IST prefers most recent version installed where possible'. Same vendor-documented switches - Anaconda's silent-install page has kept them stable across releases. The 2024.02-1 exe stays in the same folder as rollback.

**detect note**

> pathMustMatch keeps the searchExe fallback from matching the plain Python card's python.exe.
