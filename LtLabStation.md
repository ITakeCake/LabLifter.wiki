# Lt LabStation

Catalog key: `LtLabStation`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Interactive (licence) |
| Install method | `msi` |
| Version | 1.0.4 |
| Runs silently | no, attended by design |
| Detection method | `folder` |
| Expected size on disk | 250 MB |
| Desktop shortcut | Lt LabStation, strict name checking |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\Lt Labstation\Lt LabStation 1.0.4.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1 ACCEPT_EULA=yes LICENCE={{LTLABSTATION_CODE}}
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ADInstruments\Lt LabStation`
* `C:\Program Files (x86)\ADInstruments\Lt LabStation`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Lt LabStation.exe`.

## Human steps

* This installer is attended on purpose. The vendor has no working silent mode.

## Shortcut

* Desktop icon name: `Lt LabStation`
* Target: `Lt LabStation.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutName note**

> ADDED 2026-08-13 ('make sure a public desktop shortcut gets created after install AND by Verify Shortcuts'). Setting shortcutName flips this card into STRICT naming: Verify no longer accepts any vaguely-matching icon as present - a missing or wrong-named icon is rebuilt as exactly 'Lt LabStation'. Same icon name as the 1.10.6 card on purpose (never in the same room; students see one name).

**install note**

> License in License.txt next to the MSI; verify detect paths after first install Manual-step prompt restored 2026-07-27 from last year's SCI-1 runbook. Arguments set 2026-07-27: last year ran this msiexec /i with ALLUSERS=1. ALLUSERS=1 makes it a machine-wide install instead of per-user.

**install qn note**

> /qn ADDED 2026-08-04. The old arguments omitted it on purpose ('the licence step needs the wizard'), but omitting it was silently costing more than it bought: because this card sets install.arguments at all, it OVERRODE the engine's msi default of '/i "..." /qn /norestart' (Deploy-LabGUI.ps1 ~14851), so every Lt LabStation install sat on a full MSI wizard waiting for a human. Licensing is not an MSI wizard step anyway - ADInstruments licenses Lt LabStation at first launch, which is what needsOpen and License.txt already cover. Install silently, license on open.

**install licence note**

> ACCEPT_EULA + LICENCE added 2026-08-05, copied from the biology runbook's own install.bat (installer stuff\BioLTStation), which ran this exact MSI with this exact key - so the properties are field-proven, not guessed. The key also sits in License.txt next to the MSI. With the licence applied at install time there is nothing left for a human at first launch, so needsOpen is gone.

**detect note**

> Exe name taken from last year's SCI-1 script, which found it with -Filter 'Lt LabStation*.exe' under Program Files\ADInstruments. Added 2026-07-27 for the same reason as R - no shortcut target existed.
