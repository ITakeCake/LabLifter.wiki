# Pine AfterMath

Catalog key: `AfterMath`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy |
| Install method | `copy` |
| Version | 1.6.10523 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 100 MB |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Science\Pine (Aftermath)\AfterMath
```

Deployed to: `C:\Program Files\AfterMath`

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\AfterMath`
* `C:\Program Files (x86)\AfterMath`
* `C:\Program Files\Pine`
* `C:\Program Files (x86)\Pine`

Fallback search: if none of the paths hit, Program Files is searched recursively for `aftermath.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**versionLabel note**

> Evidence: payload folder ships aftermath_1_6_10523_setup.msi

**install note**

> METHOD CHANGED 2026-07-27 from msi to copy. The card ran aftermath_1_6_10523_setup.msi with NO arguments, which would have opened a wizard in the middle of an unattended batch, and its install location was a guess. TWO independent field-proven sources say AfterMath is deployed as a portable COPY: the lab's own Install_AfterMath.bat (MD AfterMath / copy ... 'C:\Program Files\AfterMath') and last year's PSADT Task-AfterMath (robocopy /MIR to 'C:\Program Files\Aftermath'). The MSIs remain on the drive under Science\Pine (Aftermath)\ if a registered install is ever wanted.

**detect note**

> Detect paths corrected 2026-07-27. The card only looked under 'Program Files\Pine', but the lab's own Install_AfterMath.bat copies the app to 'C:\Program Files\AfterMath' (and drops AFTERMATH.lnk on the Public Desktop). Both shapes are now listed so detection works whichever way it lands, with searchExe as a final fallback.
