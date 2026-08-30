# Vernier Logger Pro

Catalog key: `LoggerPro`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Install |
| Install method | `exe` |
| Version | 3.11 + 3.15/3.16.2 per room |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 1200 MB |
| First launch tracked | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Logger Pro\Install-LoggerPro.bat
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Vernier Software & Technology\Logger Pro 3`
* `C:\Program Files\Vernier Software & Technology\Logger Pro 3`

Fallback search: if none of the paths hit, Program Files is searched recursively for `LoggerPro.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: Open Logger Pro and confirm it starts. Then check C:\Program Files (x86)\Vernier Software & Technology\ and note WHICH Logger Pro versions are present - the wrapper also writes this into loggerpro-<PC>.log.
WHY WE ARE ASKING: SCI 1 111's runbook re-runs the 3.11 base installer after the update because 'they want both versions', and nobody has ever confirmed what that actually leaves behind - two installs side by side, or one downgraded. Your answer settles it.
An 'installation failed' message during the install is EXPECTED per the runbook and does not mean it failed.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**versionLabel note**

> Base is always LoggerPro3_11.exe. The update depends on the room - 3.15 for SCI1-111/SCI2-349/37345, 3.16.2 everywhere else including SCI2-249A. See Science\Logger Pro\loggerpro.json.

**install note**

> Installs base Logger Pro 3.11, then THE UPDATE THIS ROOM ACTUALLY WANTS, then optionally replays the base where the runbook asks. The room is decoded from the hostname and looked up in Science\Logger Pro\loggerpro.json; rooms not listed get the newest update we hold.

**install per room versions FIXED**

> CORRECTNESS BUG FIXED 2026-08-06. This card previously applied the 3.16.2 update to EVERY room. Four independent sources agree that is wrong for half of them:
>     packages sheet, SCI2 241 and SCI2 249A ....... Logger Pro 3.16.2
>     packages sheet, SCI2 349 and SCI1 112 ........ Logger Pro 3.15
>     postdeploy 10104 software.txt step 8 ......... run LoggerPro3_15_Update.exe
>     postdeploy 37345 'Software for 28s.docx' ..... Logger pro 3.15
> So SCI1-111 and SCI2-349 were being handed a NEWER Logger Pro than their labs asked for. Now data-driven in loggerpro.json - changing a room is a data edit, not a script change.
> The fallback is the NEWEST (3.16.2) rather than a refusal, deliberately: SCI2-249A is the one room whose hostname cannot be decoded (its room number contains a letter, which is also why SCI2-249A has no match block in rooms.json), and newest is exactly what 249A's sheet row asks for.

**install three step procedure**

> The 10104 runbook makes this a THREE-step install, not two:
>     8a. Logger Pro > install.bat
>         (the runbook warns it 'will say something about an installation failing a few times but it will still complete' - that message is EXPECTED and is not failure)
>         then run LoggerPro3_15_Update.exe
>     8b. re-run install.bat again - 'they want both versions'
> Step 8b is the rerunBase flag in loggerpro.json and is currently set ONLY for 10104, because that is the only room whose runbook asks for it.
> WHAT THE REPLAY ACTUALLY PRODUCES IS UNVERIFIED - nobody has watched it. It may install a second Logger Pro alongside, or repair/downgrade the existing one. The wrapper therefore ends by listing every Logger Pro under 'Vernier Software & Technology' with its ProductVersion into the log, so the answer gets recorded on the first real run either way.

**install base flags confirmed**

> The base flags are now cross-confirmed. Last year's SCI-1 deployment (Deploy-Application.ps1 Task-LoggerPro) used /S /v"/qn REBOOT=ReallySuppress ALLUSERS=1", and the school's own script - postdeploy 37345\logger local\install.cmd, author Rene Lopez - is a two-line file doing LoggerPro3_11.exe /S /v/qn. Same shape; ALLUSERS=1 is our addition so it lands machine-wide rather than per-user. Our staged LoggerPro3_11.exe is byte-identical to the school's copy.

**install two different 3 16 2**

> WATCH THIS IF 3.16.2 EVER MISBEHAVES. postdeploy 10107 carries 'LoggerPro3_16_2.exe' (480,293,336 B, sha B4DFD8D57E0D7371); we stage 'LoggerPro3_16_2_Update.exe' (480,048,480 B, sha 6BE89AFAA16BBA9E). Same version, DIFFERENT binaries - theirs looks like a full installer, ours like an update. Ours is applied on top of 3.11 so the update form fits this wrapper, but the full installer in 10107 is the fallback to try.

**install shortcuts are not ours**

> postdeploy carries 'Logger Pro.lnk' in 10104, 37345 and 37349 - all three point at \\cm\source\Logger Pro, i.e. the CSTEM INSTALLER SOURCE, not the application. They are how a tech reaches the media, not something to deploy to a laptop. This also explains the packages sheet note 'No longer available for direct download, CSTEM has installer'.
