# MiniTab (web app shortcut)

Catalog key: `MiniTab`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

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
Science\Minitab
```

Deployed to: `C:\Users\Public\Desktop`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Users\Public\Desktop\Minitab.url`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> This card IS the shortcut - it copies a .url onto the public desktop. Same reasoning as RStudioWeb: the shortcut engine only manages .lnk files pointing at a detected exe, and a web app has neither.

**install note**

> NOTHING IS INSTALLED. MiniTab is a browser app at https://app.minitab.com/ - confirmed by postdeploy\10103\Minitab Login Instructions.pdf, and by both room runbooks which say only 'copy the shortcut to the public desktop' (10103 item 3, 10106). The packages sheet lists MiniTab with 'Link to Web App, version not available' for the same reason. Science\Minitab\Minitab.url has been staged all along with no card pointing at it.

**install login is not ours**

> Two things this card CANNOT do, both from the PDF:
>   1. BROWSER MATTERS - the instructions say Chrome or Safari, and state explicitly that Firefox and Edge are NOT supported. On a Windows lab laptop that means students must not open it in the default Edge. Worth a word to faculty; the .url will open in whatever the machine's default browser is.
>   2. ACCOUNTS ARE PROVISIONED IN ADVANCE - sign-in is CSU SSO ('the university SSO'), and the PDF says professors must send class rosters to the campus administrator at the start of each semester to have students added. A student who was not on a roster cannot log in no matter how correct the image is. That is a semester-start administrative task, not an imaging one.
