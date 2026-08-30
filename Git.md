# Git for Windows

Catalog key: `Git`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 360 MB |
| Required by | [GitHubDesktop](GitHubDesktop) |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Git\Git-64-bit.exe
```

Arguments:

```
/VERYSILENT /NORESTART /NOCANCEL /SP- /SUPPRESSMSGBOXES /CLOSEAPPLICATIONS /RESTARTAPPLICATIONS /LOADINF="{source}\Git\git-lab.inf"
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Git\cmd\git.exe`
* `C:\Program Files (x86)\Git\cmd\git.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `git.exe`.

A fallback hit only counts if its full path matches `(?i)\\Git\\(cmd|bin)\\`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> git.exe is a command-line tool; a desktop icon pointing at it opens and instantly closes a console window. Students reach Git through Git Bash (Start Menu), through the PATH, or through the three IDEs that auto-detect it. Nothing to put on the desktop.

**install note**

> 0-click (Inno Setup). Run elevated it installs machine-wide to C:\Program Files\Git - that is the guide's 'Install for all users'. The other two required options (Git Credential Manager, Git on PATH) are set explicitly in Git\git-lab.inf via /LOADINF rather than left to the installer's defaults; the file explains why. WHY NOT WINGET: the PuTTY card documents a real field failure where campus HTTPS interception broke winget's pinned certificate on every machine. Every card in the 5105 set installs from the drive for that reason.

**install install first**

> Git is listed first in the room profile on purpose. GitHub Desktop declares requires:Git, and IntelliJ, CLion and VS Code all probe for git.exe during their own first run - installing Git first means they configure themselves instead of asking a student to.

**detect note**

> pathMustMatch is REQUIRED here, not optional. git.exe ships inside other products - GitHub Desktop carries its own copy under %LocalAppData%, and both JetBrains IDEs can bundle one - so a bare searchExe fallback would happily report Git as installed off some other application's private copy while `git --version` still fails in a student's terminal. Pinning to \Git\cmd\ or \Git\bin\ means only a real Git for Windows install counts. Same class of bug as the R/RStudio shortcut mix-up: a prefix match is not an identity match.
