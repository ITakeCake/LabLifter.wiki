# RStudio Web

Catalog key: `RStudioWeb`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Desktop Shortcut |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 1 MB |
| Desktop shortcut | none, by design |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Science\RStudio-Web
```

Deployed to: `C:\Users\Public\Desktop`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Users\Public\Desktop\RStudio Web.url`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> This card IS the shortcut - it copies a .url onto the public desktop. Letting the shortcut engine also manage it would mean two mechanisms fighting over one icon, and Verify Shortcuts only handles .lnk files pointing at a detected exe, which a web app has none of.

**install note**

> Added 2026-08-04. The biology runbook lists 'RStudioWeb' among the shortcuts that must end up on the public desktop, but no .url for it existed anywhere on the drive - only Science\Minitab\Minitab.url, which is the same idea for a different web app and which this file's format copies exactly. URL is https://posit.cloud/, taken from the packages sheet's Documentation column for rooms 142/143/145.

**install license note**

> SCI2 145's row adds 'License may need to be plugged in somehow' - posit.cloud sign-in is a per-user step this card cannot do.

**detect note**

> Detects the shortcut file itself. Nothing is installed - posit.cloud is a web app, which is why the packages sheet lists RStudio Web with 'See notes' instead of a version.
