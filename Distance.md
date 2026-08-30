# Distance 7.5

Catalog key: `Distance`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 7.5 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 500 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\d75\d75release2.exe
```

Arguments:

```
/S /ALLUSERS
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Distance 7.5`
* `C:\Program Files\Distance 7.5`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Distance.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**versionLabel note**

> Evidence: installer d75release2.exe = Distance 7.5 (also in the displayName)

**install note**

> Installer engine unidentified - runs interactively for now; find silent flags before automating Arguments corrected 2026-07-27 to match last year's field-proven SCI-1 switches. card had NO arguments -> interactive wizard mid-batch. Last year: /S /ALLUSERS.
