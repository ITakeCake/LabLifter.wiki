# Vernier Spectral Analysis

Catalog key: `VernierSpectral`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Version | 5.1.0-2993 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 300 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Vernier-Spectral-Analysis\silent-msi\Install-VernierSpectral-5.1.0.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Vernier Spectral Analysis`
* `C:\Program Files (x86)\Vernier Spectral Analysis`
* `C:\Program Files\Vernier Software & Technology\Spectral Analysis`
* `C:\Program Files (x86)\Vernier Software & Technology\Spectral Analysis`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Spectral Analysis.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> REWIRED 2026-08-05 to Vernier's own IT 'Silent Installer' zip: 5.1.0 over 5.0.0 is a deliberate call. The zip's MSI is an EXEMSI.COM wrapper that runs Vernier-Spectral-Analysis-5.1.0-2993.exe with a fixed /S and elevates it itself (read from the MSI Property table), so it lands in the same folders the detect block lists. The wrapper bat installs vc_redist.x86 first because Vernier's readme names VC++ 2017 x86 as a hard runtime prerequisite. This replaces the old consumer-NSIS exe + community-documented '/allusers /S' - silence is now vendor-blessed, not inferred. Old exe kept one folder up as rollback.

**detect note**

> Detect paths corrected 2026-07-27. The card looked under 'Vernier Software & Technology\Spectral Analysis', but last year's script located the product's uninstaller at 'C:\Program Files\Vernier Spectral Analysis\...' (and both 32/64 variants). Both shapes now listed plus searchExe. UNCERTAIN: the card's searchExe is 'Spectral Analysis.exe' while last year's script searched for 'Vernier Spectral Analysis.exe'. Detection no longer depends on it (the verified FOLDER paths above carry that), but the Public-Desktop shortcut does - if the shortcut chip shows red after a real install, correct searchExe/shortcutTarget to the actual exe name and the chip will go green.
