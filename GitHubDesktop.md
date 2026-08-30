# GitHub Desktop

Catalog key: `GitHubDesktop`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 350 MB |
| Requires first | [Git](Git) |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
GitHubDesktop\GitHubDesktopSetup-x64.msi
```

Arguments:

```
/i "{file}" /qn /norestart
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\GitHub Desktop\GitHubDesktop.exe`
* `C:\Program Files (x86)\GitHub Desktop\GitHubDesktop.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `GitHubDesktop.exe`.

A fallback hit only counts if its full path matches `(?i)\\Program Files( \(x86\))?\\GitHub Desktop(\\|$)`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> 0-click. This is GitHub's DEPLOYMENT msi (the one published for exactly this purpose), not the consumer .exe - the .exe installs per-user into whoever runs it and would be useless here. Download it from https://central.github.com/deployments/desktop/desktop/latest/win32/msi ; scripts\Get-5105Sources.ps1 does that.

**install per user by design**

> HOW THIS ACTUALLY BEHAVES, so nobody files it as a bug: the MSI puts a machine-wide stub in C:\Program Files\GitHub Desktop. The real application still unpacks into each user's profile the first time THAT user launches it - a few seconds of 'installing' on first run, then normal. That is the vendor's design and there is no machine-wide runtime available. It is fine on a lab laptop; it just means the first launch of a fresh student profile is slow and needs a moment of network. It also means detection can only ever prove the stub is present - which is the honest limit of what the image can guarantee.

**install requires note**

> requires:Git matches the guide. GitHub Desktop ships an embedded Git for its own operations, so it will run without the Git card - but the students' terminals will not, and the guide asks for Git first.

**detect note**

> pathMustMatch pins detection to the MACHINE-WIDE copy on purpose. GitHub Desktop's normal consumer installer is a per-user Squirrel package that lives in %LocalAppData%\GitHubDesktop, and once the imaging tech opens the app once, THEIR profile has a GitHubDesktop.exe that the recursive fallback would find - reporting the card green on a machine where no student can launch it. Only Program Files counts.
