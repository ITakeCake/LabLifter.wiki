# Lt LabStation Course Content

Catalog key: `LabCourse`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 5200 MB |
| First launch tracked | yes |
| Desktop shortcut | AD Instruments, strict name checking |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Science\AD Instruments
```

Deployed to: `C:\AD Instruments`

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\AD Instruments`

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Did you open a few lessons from the AD Instruments desktop folder in Lt LabStation to confirm they load? (content lives at C:\AD Instruments)

## Shortcut

* Desktop icon name: `AD Instruments`
* Target: `C:\AD Instruments`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**rename note**

> FULL RENAME 'Lab Course' -> 'AD Instruments' (2026-08-13): icon AND the on-disk folder AND the source folder. Done while the deployed fleet was ONE machine - and that machine's folder had already been hand-renamed to AD Instruments, so it detects green as-is. Safe because the 2026-08-06 investigation proved Lt LabStation itself never references the path (no lesson catalogue or index anywhere; Open Lesson is a plain file browser). CAUTION for any straggler machine still carrying C:\Lab Course from the runbook era: the card reads red there and installing lays a FRESH 5.2 GB copy beside the old folder - rename the old folder to 'AD Instruments' by hand FIRST (instant), then the card reads green with no copy.

**shortcut note**

> FOLDER SHORTCUT, added 2026-08-06 at request. This card carried noShortcut:true because there is no application to launch - which left 5.2 GB of lessons with no way in from the desktop.
> WHY A FOLDER ICON IS THE RIGHT ANSWER: .lesson files are self-contained ZIP archives (verified on the bench - magic bytes PK, 1.7 MB to 63 MB each) that Lt LabStation opens as DOCUMENTS. It never indexes them. C:\\ProgramData\\ADInstruments\\Lt LabStation\\ holds only logs and data-server-logs - no lesson catalogue, no import store - and nothing on the machine references C:\\Lab Course or .lesson at all. So the app's Open Lesson button is a FILE BROWSER, not a library, and a tech or student needs a way to reach the folder.
> ENGINE SUPPORT: Resolve-AppExePath gained rooted-directory resolution for this. Only ABSOLUTE shortcutTargets may resolve to a folder, so every other card's bare exe name (Rgui.exe, LoggerPro.exe) is unaffected. New-AppShortcut sets WorkingDirectory to the folder itself and says Open rather than Launch.
> VERIFY SHORTCUTS NOW COVERS IT: dropping noShortcut is what makes Invoke-VerifyShortcuts include this card, since it walks every installed applicable card. Delete the icon, run Verify Shortcuts, it comes back. That is why this was done on the existing card rather than as a separate one.

**install note**

> The biology runbook says 'Copy the Lab Courses folder to the C Drive - the shortcuts in the above step point to this folder'. Its own install.bat pulls this from \\cm\source\BioLTStation\LtStation course, a share that is not reachable off-campus; this card carries a local copy instead. WAS C:\Lab Course until the 2026-08-13 rename (see _rename_note); any runbook-era per-lesson desktop shortcuts recorded the OLD path and need recreating if a machine actually has them.

**install verify note**

> Runbook step after this: 'once LT LabStation is installed, launch a few of the shortcuts to confirm they open'.

**install completed note**

> PAYLOAD WAS INCOMPLETE until 2026-08-05. The staged copy had 3 course folders / 77 files / 1.8 GB; [Lab Manager]'s USB has 7 / 245 / 5.1 GB. Missing were 'Getting Started', 'LabStation - Biology', 'LabStation - Neuroscience' and 'LabStation - Psychophysiology' - so most Lt LabStation lesson shortcuts would have opened onto nothing. All seven are now staged.

**detect note**

> Plain folder check - this is content, not a program, so there is no exe to find.
