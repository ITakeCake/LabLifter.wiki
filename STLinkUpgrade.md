# ST-Link Firmware Upgrader

Catalog key: `STLinkUpgrade`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `path` |
| Desktop shortcut | none, by design |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
stsw-link007\Windows
```

Deployed to: `C:\Program Files\ST-LinkUpgrade`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ST-LinkUpgrade\ST-LinkUpgrade.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `ST-LinkUpgrade.exe`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STSW-LINK007: portable firmware-upgrade utility for ST-Link probes (whole Windows folder copied - the exe needs STLinkUSBDriver.dll beside it). Deliberately in NO room profile - it only appears in the All view. Techs run it manually with a board attached to update ST-Link firmware.
