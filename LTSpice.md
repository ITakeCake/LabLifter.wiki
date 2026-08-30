# LTSpice

Catalog key: `LTSpice`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 500 MB |
| First launch tracked | yes |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
LTspice64-26.0.2.msi
```

Arguments:

```
/i "{file}" /qn ALLUSERS=1 /norestart
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ADI\LTspice\LTspice.exe`
* `C:\Program Files (x86)\ADI\LTspice\LTspice.exe`
* `C:\Users\*\AppData\Local\Programs\ADI\LTspice\LTspice.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `LTspice.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Did you open LTSpice and let it check for updates on launch? (needs internet)

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Updated 24.1.9 -> 26.0.2 (2026-07-17, ADI direct download, signature-verified) - fixes the ECE field-test note 'needed to update on launch'. Versioned filename feeds the card's version chip. ALLUSERS=1 ADDED 2026-07-27 after a full-install run. The MSI ran with only /qn, so it installed PER-USER under C:\Users\<user>\AppData\Local\Programs\ADI\LTspice - confirmed by the log's install.verified detail and by the Public Desktop shortcut pointing there. It reported SUCCESS, but students logging in would not have had LTSpice at all, and the card's Program Files detect paths correctly reported it MISSING.
