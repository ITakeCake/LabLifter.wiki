# Digilent WaveForms

Catalog key: `WaveForms`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 600 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
digilent.waveforms_64bit.exe
```

Arguments:

```
/S /AllUsers
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Digilent\WaveForms3\WaveForms.exe`
* `C:\Program Files\Digilent\WaveForms3\WaveForms.exe`
* `C:\Program Files\Digilent\WaveForms\WaveForms.exe`
* `C:\Program Files (x86)\Digilent\WaveForms\WaveForms.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `WaveForms.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**detect note**

> Path CORRECTED 2026-07-27. The card looked for Digilent\WaveForms\, but Digilent actually installs to Digilent\WaveForms3\ - verified on this machine. So WaveForms was missed by every primary path on EVERY machine and only found via the slow recursive fallback. WaveForms3 now leads; the old names are kept as fallbacks.
