# Thorlabs EDU-QOP1 (Quantum Optics Kit)

Catalog key: `EDUQOP1`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 1.2.1.3 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 1500 MB |
| Desktop shortcut | EDU-QOP1, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\EDU-QOP1\installer-v1.2.1.3\install.exe
```

Arguments:

```
/q /AcceptLicenses yes /r:n
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Thorlabs\EDU-QOP1`
* `C:\Program Files (x86)\Thorlabs\EDU-QOP1`

Fallback search: if none of the paths hit, Program Files is searched recursively for `EDU-QOP1.exe`.

## Shortcut

* Desktop icon name: `EDU-QOP1`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutName note**

> Without this the icon takes the card title, parentheses and all: 'Thorlabs EDU-QOP1 (Quantum Optics Kit).lnk'. EDU-QOP1.exe is VERIFIED - read from the File table of the installer's own bin\dp\install.msi, which also confirms the install path C:\Program Files\Thorlabs\EDU-QOP1.

**install note**

> STAGED 2026-08-05 from installer-edu-qop1-v1.2.1.3.zip (Thorlabs). This is a classic NI MetaInstaller (install.exe + install.ini with [Dialogs]/[Distribution] + nidist.id + bin\pN part dirs) - the layout LabVIEW's Application Builder produces. Switches are NI's documented MetaInstaller silent syntax (/q quiet, /AcceptLicenses yes, /r:n suppress reboot) - correct for the engine but UNVERIFIED against this specific package. The sheet's '1.0.25' rows gave no real version; the zip is v1.2.1.3. Detect paths remain guesses - verify both on the 10108 field test.
