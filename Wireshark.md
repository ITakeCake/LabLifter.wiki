# Wireshark

Catalog key: `Wireshark`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Interactive (bundled Npcap wizard) |
| Install method | `exe` |
| Runs silently | no, attended by design |
| Detection method | `path` |
| Expected size on disk | 700 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Wireshark\Wireshark-4.6.7-x64.exe
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Wireshark\Wireshark.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Wireshark.exe`.

## Human steps

* This installer is attended on purpose. The vendor has no working silent mode.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> INTERACTIVE on purpose (2026-07-17): this exe BUNDLES npcap-1.88 + USBPcap and offers them during the wizard - the only way to get packet capture without an Npcap OEM license. Silent /S exists but SKIPS the bundled Npcap (OEM-only feature), which recreates the 'no capture driver' problem, so no arguments here. Tech: click through and ACCEPT the Npcap step. Previous winget+MSI route (silent, but never installs Npcap) retired; the MSI stays in this folder for a future OEM-silent combo (see Npcap\PUT-NPCAP-OEM-HERE.txt). Interactive by design - the bundled Npcap installer has no silent mode in the free edition (accepted deliberately). Install All pauses here for the Npcap click-through.
