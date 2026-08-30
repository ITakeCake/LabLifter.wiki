# Lt LabStation 1.10.6

Catalog key: `LtLabStation1106`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Version | 1.10.6 |
| Runs silently | yes |
| Detection method | `registry` |
| Expected size on disk | 350 MB |
| Desktop shortcut | Lt LabStation, strict name checking |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\Lt Labstation\Lt LabStation 1.10.6.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1 ACCEPT_TERMS=yes LICENCE={{LTLABSTATION_CODE}}
```

## Detection

Reads a registry value and compares it.

Registry key: `HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\{363582BC-99B9-4F9C-A81F-5C834C28FD29}`

Registry value: `DisplayVersion`

## Shortcut

* Desktop icon name: `Lt LabStation`
* Target: `C:\Program Files (x86)\ADInstruments\Lt LabStation\Lt LabStation.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutTarget note**

> Registry detect gives the shortcut engine no folder to search, so the target is absolute. Path read from an msiexec /a admin-image of the 1.10.6 MSI (PFiles\ADInstruments\Lt LabStation\Lt LabStation.exe; x86 package, so Program Files (x86)).

**shortcutName note**

> Same icon name as the 1.0.4 card on purpose: the two cards are never in the same room, and a student should see 'Lt LabStation' regardless of which version the cart got - not 'Lt LabStation 1.10.6'.

**install note**

> ADDED 2026-08-05. The packages sheet's '1.0.6' is a truncation of 1.10.6 - ADInstruments ships 1.10.6 and 1.8.10, no 1.0.6 exists; this MSI's ProductVersion reads 1.10.6400.5964. Same licence key as the 1.0.4 card (License.txt / biology runbook install.bat); the 1.10.6 Property table confirms LICENCE is still a real installable property.

**install upgrade note**

> Shares UpgradeCode with 1.0.4 - Windows treats them as ONE product, so installing this on a 1.0.4 machine performs a major upgrade (1.0.4 is removed) and side-by-side is impossible. That also means SCI2 chemistry's '1.8.7 AND 1.0.6' request may be unsatisfiable as written - OPEN QUESTION for the chem faculty; 1.8.7 media is not on disk anyway.

**install terms fix**

> ACCEPT_EULA -> ACCEPT_TERMS, 2026-08-06. THIS WAS A REAL BUG and it is why Lt LabStation opened saying 'has not been installed correctly, please reinstall'. The property name is VERSION-SPECIFIC, confirmed by reading both MSIs' CustomAction and InstallExecuteSequence tables:
>     1.0.4  : SetEULA  -> --eulaAccepted   condition ACCEPT_EULA="yes"
>     1.10.6 : SetTERMS -> --termsAccepted  condition ACCEPT_TERMS="yes"
> We inherited ACCEPT_EULA from the biology runbook's install.bat, which was written for 1.0.4. 1.10.6 accepts the old name as a property but never reads it, so its setup ran with the terms flag EMPTY, exited 0, and never wrote legal-terms.json - and the app fails its startup check on every launch. The licence itself was always fine; this was never a licensing problem. Do NOT 'tidy' the 1.0.4 card to match - that one genuinely needs the older name.

**install repair without reinstall**

> A machine already broken by the old argument does NOT need a reinstall. Run elevated:
>   "C:\Program Files (x86)\ADInstruments\Lt LabStation\Lt LabStation.exe" --runSetup --quiet --termsAccepted --licence {{LTLABSTATION_CODE}}
> That writes the missing terms record and the error stops.

**detect note**

> Registry detect ON PURPOSE: 1.10.6 installs to the same folder as 1.0.4 AND shares its UpgradeCode {79A0FC00-A493-11E6-8502-47DA17B71CBB}, so a folder check cannot tell the two cards apart. This key is 1.10.6's own ProductCode in the x86 uninstall hive (MSI Template is Intel, hence WOW6432Node) - it exists exactly when 1.10.6 itself is on the machine.
