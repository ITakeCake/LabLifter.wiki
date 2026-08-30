# ImageJ

Catalog key: `ImageJ`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 35 MB |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Science\ImageJ
```

Deployed to: `C:\Program Files\ImageJ`

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ImageJ`
* `C:\Program Files (x86)\ImageJ`

Fallback search: if none of the paths hit, Program Files is searched recursively for `ImageJ.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**NASPROD SHORTCUT TRAP**

> DO NOT RE-COPY THIS PAYLOAD FROM POSTDEPLOY. Three separate runbooks (10104, 10105, 10106) shout the same warning in capitals: '>MAKE SURE IT'S POINTING TO THE C: DRIVE AND NOT NASPROD<'. Verified 2026-08-06 why they bother - postdeploy's own ImageJ folders contain TWO shortcuts with near-identical names:
>     10103\ImageJ\ImageJ.lnk ............. -> \\fileserver\labtechs\Postdeploy\10103\ImageJ\ImageJ.exe   BAD
>     10106\ImageJ\ImageJ.lnk ............. -> \\fileserver\labtechs\Postdeploy\10106\ImageJ\ImageJ.exe   BAD
>     10105\ImageJ\ImageJ - Shortcut.lnk .. -> C:\Program Files\ImageJ\ImageJ.exe                        good
>     10106\ImageJ\ImageJ - Shortcut.lnk .. -> C:\Program Files\ImageJ\ImageJ.exe                        good
> A tech told to 'copy the shortcut in that folder' has a coin-flip chance of taking the network one, and a laptop that leaves the building then has an ImageJ icon that does nothing.
> OUR STAGED PAYLOAD IS CLEAN: Science\ImageJ\ImageJ.lnk points at C:\Program Files\ImageJ\ImageJ.exe. LabDeploy is immune to this by construction anyway - the copy lands in C:\Program Files\ImageJ and the shortcut engine aims at the DETECTED local exe rather than at any shipped .lnk. Only a well-meaning manual re-copy from postdeploy could reintroduce it.

**install note**

> expectedSizeMB added 2026-07-27 (35 MB): the card had none, so its progress bar ran indeterminate instead of showing real percent. Payload measures 27 MB and this is a straight copy install, so consumed size is about the same.
