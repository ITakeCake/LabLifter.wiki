# Npcap (packet capture driver)

Catalog key: `Npcap`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 10 MB |
| Desktop shortcut | none, by design |
| Included in Install All | no |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Npcap\npcap-1.88.exe
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Npcap`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> FREE edition, INTERACTIVE on purpose (free Npcap has no silent mode - that's OEM-only). LICENSE: free Npcap allows max 5 installs per organization - bench/test machines only, NOT fleet-wide. Kept out of every room profile AND flagged excludeFromInstallAll (added 2026-07-27). The room-profile omission alone was NOT sufficient and the old note here was wrong to claim it was: 'Install All Missing' walks the cards currently on screen, so selecting '--- All Applications ---' and clicking it DID sweep Npcap into the batch - one such run per machine would have breached the 5-install limit fleet-wide. The flag makes the batch skip it (logged as installall.excluded) while it stays installable from its own card. Fleet deployment awaits the Npcap OEM purchase (P2P, npcap.com/oem/internal); when npcap-oem.exe arrives, swap sourceSub, add arguments /S, add requires:[Npcap] to Wireshark, and drop this flag.
