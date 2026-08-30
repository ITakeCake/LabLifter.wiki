# LabChart Licence - SCI2 Biology (142/143/145)

Catalog key: `LabChartLicenseSci2Bio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 1 MB |
| Requires first | [LabChart](LabChart) |
| Install order override | 95 |
| Desktop shortcut | none, by design |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Science\LabChart-License\SCI2-Bio
```

Deployed to: `C:\ProgramData\ADInstruments`

Companion card. Installing [LabChart](LabChart) from its own card, not just from Install All, automatically queues this one too.

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\ProgramData\ADInstruments\LabChart8`

Fallback search: if none of the paths hit, Program Files is searched recursively for `*.ADICfg`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> WHY THIS CARD EXISTS: LabChart cannot be licensed from the command line - its MSI exposes no licence property, only ShowUserRegistrationDlg, which merely decides whether the nag appears. So the LabChart card installs silently and then has to stop and ask a human to type the same three fields on every laptop in a cart. ADInstruments documents the way out: activate one machine, then copy the config it writes to the same path everywhere. destination is the ADInstruments ROOT, not the LabChart8 subfolder, because Harvest-LabChartLicense.ps1 preserves each file's path relative to that root.

**install scope**

> SCOPE SEPARATION IS THE POINT (2026-08-05). The harvested config carries whatever Name/Organization/Code was typed on the machine it came from, so ONE shared licence card would silently cross-license carts: harvest off a biology laptop and every SCI-1 machine inherits the bio registration. Two cards, two folders, two room sets, and neither card is ever added to the other's rooms. Today both scopes happen to carry the same code ({{LABCHART_SCI_CODE}}) - that is a coincidence of timing, not a reason to merge them. SCI2-349 (chemistry) is deliberately covered by NEITHER card: different department, and nobody has said whose licence it uses, so 349 keeps typing by hand.

**install unverified**

> UNPROVEN UNTIL TESTED ON A SECOND MACHINE OF THE SAME SCOPE. If LabChart's config is bound to hardware rather than just carrying the code, copying it licenses nothing and LabChart still prompts. There is no way to know without trying it on laptop two. If it fails, delete this card - nothing else depends on it and licensing simply stays a manual step.

**install harvested**

> PAYLOAD LIVE 2026-08-06. Harvested from a bench machine running LabChart 8.1.31, registered Name '[Lab Manager]' / Org 'UNIV' / Code {{LABCHART_SCI_CODE}}. Verified by restarting LabChart and reading its own boot log, which prints the registration back in clear text - see _verify below. Payload is a single file: LabChart8\Application Configuration.ADICfg (192 bytes, encrypted).

**install portable**

> PORTABILITY IS PROVEN, not assumed. LabChart's boot log shows it deriving activation from MAC addresses and hard-disk serials, then logging 'LicenceGetsFreePassFromActivation()' - this is a CLASSROOM licence, which skips machine binding entirely. That is why one config file works on every laptop, and it matches ADInstruments' own KB ('deploy LabChart via command line and insert a departmental license code'), which prescribes exactly this copy.

**install verify**

> TO CHECK ANY LAPTOP'S REGISTRATION without decrypting anything: open C:\ProgramData\ADInstruments\LabChart8\ADIChartBootLog*-Latest.txt and look for the 'Licenses' block. LabChart writes Name, Organization and the code prefix there in clear text on every launch. That is how the earlier 'Jenni Cressi' typo was caught.

**install autoFollow note**

> autoFollow makes this card an inseparable companion of LabChart: installing LabChart from its own card - not just Install All - automatically queues this one. Without it, install.requires only guaranteed the ORDER (LabChart before licence) and a tech installing LabChart alone got no licence and no hint a second card existed. Opt-in on purpose: RStudio requires R, and clicking Install on R must not silently drag RStudio along. Only room-visible cards follow, so a bio laptop pulls the bio licence and SCI2-349 - which has no licence card - pulls nothing.

**detect note**

> Detects the activation config itself - this card copies a licence file and installs no program. searchExe is a WILDCARD on purpose: ADInstruments' guidance names 'Application Configuration.ADICfg' but predates 8.1.31, so the harvest script captures whatever .ADICfg really exists. VERIFY this path on the pilot - if the real folder turns out to be 'LabChart 8' with a space, correct it. NOTE both scope cards share this detect, so on any given machine it only ever proves A licence landed, not WHICH scope's - correct, because a machine only ever belongs to one scope and only one card is in its room.
