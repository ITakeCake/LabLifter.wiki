# Python 3.14

Catalog key: `Python`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 3.14.6 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 160 MB |
| Required by | [PythonPath](PythonPath) |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Python\python-3.14.6-amd64.exe
```

Arguments:

```
/quiet InstallAllUsers=1 PrependPath=1 Include_test=0
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Python3*\python.exe`
* `C:\Program Files (x86)\Python3*\python.exe`
* `C:\Program Files\Python314\python.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `python.exe`.

A fallback hit only counts if its full path matches `Python3`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**version note**

> Detection deliberately accepts ANY Python 3.x (see detect._note) - tightening it to 3.14 would mark every lab PC running an older 3.x as Missing and force a fleet-wide reinstall, leaving two Pythons fighting over PATH. Nothing in apps.json declares requires:Python, and Arduino Lab for MicroPython targets on-board MicroPython, not the desktop interpreter. versionLabel added 2026-07-27 so the drift is VISIBLE instead of silent: a machine on 3.13 now shows '[installed v3.13.x - the drive has v3.14.6]' on the card, and the tech decides per machine. Bump this string whenever the bundled installer changes.

**path field report**

> 2026-08-21: "It throws the correct version but the execution app alias is defaulting to a local version that isn't added to path". DIAGNOSIS: not an alias problem. Windows ships 0-byte App Execution Alias stubs for python.exe/python3.exe in %LOCALAPPDATA%\Microsoft\WindowsApps, and that folder is on every user's USER path. Windows searches SYSTEM path entries BEFORE user ones, so on a healthy machine the real interpreter shadows the stub - confirmed on the bench, where `where.exe python` lists C:\Program Files\Python313\python.exe (105816 bytes) ahead of the WindowsApps stub (0 bytes). The stub can only win when the real Python is ABSENT FROM THE SYSTEM PATH. So the bug is a missing system PATH entry.

**why prependpath can miss**

> PrependPath=1 is passed on every run and is correct, but it is applied on a FRESH install only. When the installer finds the same version already present it runs in modify/repair mode and does not re-apply the PATH options - and the field logs show several Python runs that exited 0 in about 12 seconds having consumed no disk, which are repairs, not installs. A pre-existing PER-USER Python (student-installed, or baked into an image) produces the same end state: `python --version` answers correctly while nothing is on the system path. THIS card cannot detect any of that - detect:path only proves python.exe exists on disk, which is true either way. That is what the separate PythonPath card is for.

**recovery for existing machines**

> The fix is a SEPARATE card, PythonPath, rather than a post-install hook on this one. Reasons: (1) it is visible - a tech sees its own red row saying the PATH is wrong, instead of a subtitle on a green card; (2) its detect method (envpath) re-reads the real system PATH on EVERY scan, so it is ground truth, where a post-install marker would only record that the step once ran and would keep claiming success after someone edited PATH; (3) install.requires=Python makes it unusable-before-Python by construction, and the engine installs Python first if it is missing. This card is left deliberately unchanged.

**install note**

> python.org STANDALONE installer per ECE list (NOT the Python Install Manager msix - ECE explicitly rejected it). All-users install + PrependPath=1 so python runs in CMD without manual PATH edits.

**detect note**

> Path WILDCARDED 2026-07-27. It hardcoded Python314, so it silently missed any other minor version - proven on this machine, which has Python313 and was only found by the slow recursive searchExe fallback. Hardcoding also meant the card would break the moment the bundled installer is updated. pathMustMatch=Python3 still stops the fallback matching an unrelated python.exe.
