# Thorlabs Kinesis

Catalog key: `ThorlabsKinesis`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 1.14.60 (32-bit wow64) |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 700 MB |
| Desktop shortcut | Thorlabs Kinesis, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Thorlabs-Kinesis\thorlabs_kinesis_setup_27990_wow64.exe
```

Arguments:

```
/s /v"/qn REBOOT=ReallySuppress"
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Thorlabs\Kinesis`
* `C:\Program Files (x86)\Thorlabs\Kinesis`

Fallback search: if none of the paths hit, Program Files is searched recursively for `Thorlabs.MotionControl.Kinesis.exe`.

## Shortcut

* Desktop icon name: `Thorlabs Kinesis`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-05. The wow64 (32-bit) build ON PURPOSE: Kinesis DLLs must match LabVIEW's bitness and our LabVIEW 2021 SP1 is 32-bit. Binary VersionInfo reads 1.14.60 (filename build 27990). Switches are the InstallShield Basic-MSI convention - the exe carries ISSetup.dll and no Suite markers - INFERRED, not Thorlabs-documented, same confidence tier as QuantStudio/SpectroFlo. Verify on the 10108 field test.

**install silent suspect**

> SAME BUG CLASS AS QUANTSTUDIO, found 2026-08-06. This binary carries ISSetup.dll, i.e. it is an InstallShield INSTALLSCRIPT project. For that project type '/s' means 'replay the recorded response file setup.iss', NOT 'be quiet', and '/v' (pass-through to msiexec) is Basic-MSI syntax this project never uses. So the current arguments do not make it silent. Proven for SpectroFlo on this bench: the card launched with /s /v"/qn REBOOT=ReallySuppress" and the installer put an interactive 'Choose Directory For Extracted Files' dialog on screen for its bundled SQL Server Express.
> THE FIX, same recipe that worked for QuantStudio:
>   1. setup.exe /r /f1"C:\Temp\<app>.iss"   <- walk the wizard once
>   2. ship the .iss beside the installer
>   3. arguments: /s /f1"{source}\Science\<folder>\setup.iss" /f2"%TEMP%\<app>-silent.log" /SMS
>   4. confirm ResultCode=0 in the /f2 log
> /SMS matters: InstallShield setup.exe otherwise returns in seconds while the install continues in the background, and LabDeploy declares success early - QuantStudio went green 28 seconds before its install finished, and the app errored when opened in that window.
> KINESIS IS UNTESTED but carries the same ISSetup.dll marker, so treat its current '/s /v"/qn REBOOT=ReallySuppress"' as probably-not-silent until a real 249A run proves otherwise. Its payload is fully compressed and cannot be inspected without running it, so the field test is the only way to know.

**detect searchExe note**

> Changed from 'Kinesis.exe' 2026-08-05 on real evidence. The Kinesis installer's payload is fully compressed (7-Zip yields only PE sections; no readable strings), so it cannot be inspected without running it. BUT the EDU-QOP1 MSI - also Thorlabs, also staged here - bundles the Kinesis motion control suite, and its File table names the application 'Thorlabs.MotionControl.Kinesis.exe'. There is no 'Kinesis.exe' anywhere in it. That same MSI also shows Thorlabs' folder convention is ProgramFiles64Folder\Thorlabs\<Product>, which is why the detect PATHS below are kept as they are. STILL UNVERIFIED for the standalone Kinesis installer - detection rests on the folder check, so a wrong exe name costs a desktop icon, not a red card. The 249A field test settles it.
