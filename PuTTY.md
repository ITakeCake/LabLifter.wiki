# PuTTY

Catalog key: `PuTTY`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 50 MB |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
PuTTY\PuTTY_0.84.0.0_Machine_X64_wix_en-US.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1
```

Fallback if the primary payload fails: `{'method': 'winget', 'id': 'PuTTY.PuTTY'}`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\PuTTY\putty.exe`
* `C:\Program Files (x86)\PuTTY\putty.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `putty.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> SWITCHED FROM winget TO THE LOCAL MSI 2026-07-28, after a real field failure on 10101LAB34-01. winget exited -1978335138 = 0x8A15005E = APPINSTALLER_CLI_ERROR_PINNED_CERTIFICATE_MISMATCH ('The server certificate did not match any of the expected values'). winget PINS Microsoft's TLS certificate, and something on the campus network is intercepting HTTPS and re-signing it, so winget refuses every download. That is a network-policy conflict, not a PuTTY problem, and it will fail IDENTICALLY on all 60 machines - PuTTY was the only winget-primary card on the drive. The MSI (3.68 MB, machine-wide WiX build, already shipped in PuTTY\) needs no network at all. The old winget path is kept as the FALLBACK so nothing is lost if the MSI is ever missing. Before this change the card still succeeded eventually - the automatic fallback re-queued it to the END of the batch - but it burned a winget attempt, showed an alarming orange card mid-run, and depended on the fallback firing correctly every time. ARGUMENTS UNVERIFIED: /qn /norestart ALLUSERS=1 is the standard WiX silent form and the filename says Machine_X64 (already machine-scoped), but confirm on the first run and check detect finds C:\Program Files\PuTTY\putty.exe.
