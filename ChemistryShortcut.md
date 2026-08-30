# Chemistry Shortcut (Public Desktop)

Catalog key: `ChemistryShortcut`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 1 MB |
| Install order override | 95 |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Chemistry\CopyShortcut.bat
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Users\Public\Desktop\Chemistry-Shortcut.LNK`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> This card's whole job IS a shortcut - there is no application to launch separately.

**install note**

> WHY THIS CARD EXISTS. Science\Chemistry\ has been staged in LabDeploy-InstallerSources for some time with NO card pointing at it - work someone did that never got wired in. The postdeploy runbooks prove it is required:
>   10104 'software.txt' step 6: "Chemistry shortcut - chemistry > CopyShortcut.Bat - Make sure Chemistry-Shortcut is on the public desktop"
>   37349 'softare.txt' step 8: "Chemistry Shortcut"
>   37345 also carries a file literally named '2 chemistry shortcut'.
> The bat is a one-liner: copy /Y its own Chemistry-Shortcut.LNK to C:\Users\Public\Desktop. Using the bat rather than a copy card is deliberate - a copy card pointed at the folder would also drag CopyShortcut.bat and Thumbs.db onto the public desktop.

**install target is a network share ON PURPOSE**

> The shortcut points at \\fileserver\share$\Chemistry and that is CORRECT - do not 'fix' it to a local path. From the bat's own comments: "This is a space for the Chemistry IST to update files used in their labs. They update content, we make sure shortcuts stay on the desktop." The content lives on the share by design so the chemistry IST can update it without re-imaging.
> CONTRAST WITH IMAGEJ, which is the opposite case: 10104, 10105 and 10106 all shout ">MAKE SURE IT'S POINTING TO THE C: DRIVE AND NOT NASPROD<" because ImageJ must run locally. Two shortcuts, two opposite rules - hence this note.

**install verified**

> Staged copy is byte-identical to the postdeploy master: Chemistry-Shortcut.lnk sha C950AF9B2B3A and CopyShortcut.bat sha 172D9841B6F4 both match stuffywuffy\10104\Chemistry\ exactly (checked 2026-08-06). Only Thumbs.db differs, which is a Windows thumbnail cache and is not deployed.

**install rooms**

> Chemistry rooms only: SCI1-111 (the SCI-1 chemistry cart, called 111 here and 112 on the packages sheet) and SCI2-349. Not a biology card.

**detect note**

> method:path on the .LNK itself, because the shortcut IS the deliverable. Do NOT be tempted to test whether \\fileserver\share$\Chemistry resolves - that share is unreachable off-network and from the imaging bench, and a machine can be correctly configured while the share is unreachable.
