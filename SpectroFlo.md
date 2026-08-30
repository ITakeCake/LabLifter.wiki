# Cytek SpectroFlo

Catalog key: `SpectroFlo`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Attended Install |
| Install method | `exe` |
| Version | 3.0.3 |
| Runs silently | no, attended by design |
| Detection method | `path` |
| Expected size on disk | 1200 MB |
| Required by | [SpectroFloConfig](SpectroFloConfig) |
| First launch tracked | yes |
| Desktop shortcut | SpectroFlo, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\SpectroFlo\SpectroFlo_Setup_3.0.3.exe
```

Installing this card also queues: [SpectroFloConfig](SpectroFloConfig).

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Cytekbio\SpectroFlo\SpectroFlo.exe`
* `C:\Program Files (x86)\Cytekbio\SpectroFlo\SpectroFlo.exe`
* `C:\Program Files\Cytek Biosciences\SpectroFlo\SpectroFlo.exe`
* `C:\Program Files (x86)\Cytek Biosciences\SpectroFlo\SpectroFlo.exe`

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: SpectroFlo is an ATTENDED install - it cannot be made silent. Click it through. Two things to get right:
(1) When it asks where to extract SQL files, use C:\Temp\SpectroFlo-SQLEXPR - a machine-level path, NOT one under your own user profile.
(2) On the "Instrument Configurations" screen the defaults are WRONG on all four. Set: Northern Lights / 1 Laser / Plate Loader = No / Organised by Date = Yes. On 3.0.3 a fifth Worklist question should NOT appear - tell the admin if it does, it means the wrong build ran.
If SQL Server Setup opens its own wizard, or says the password does not meet strong password requirements, STOP - that is the domain password policy, not something to fix by hand.
STAGE 2 IS UNRESOLVED: the runbook says it needs [Lab Manager] USB drive, and we have never seen that drive. Answering the four settings above may be all it means, but nobody has confirmed it. Expect 10-20 minutes. Did stage 1 install and open?
* This installer is attended on purpose. The vendor has no working silent mode.

## Shortcut

* Desktop icon name: `SpectroFlo`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff'. The packages sheet said 'N/A as of 6/25/26' and the handoff assumed the vendor had pulled it - wrong: v3.0.3 was on hand all along. Version verified 3.0.3 from the binary. ARGUMENTS ARE INFERRED: the binary is confirmed InstallShield, but Cytek publishes no silent-install switches and states SpectroFlo was not designed for server deployment.

**install stage2**

> THIS CARD CAN ONLY EVER DO HALF THE JOB. The science runbook is explicit: 'First stage install v3.0.3, need [Lab Manager]'s USB drive for second stage (run 3.0.3, not 2.2.0.4)'. Stage-2 answers are in 'SpectroFlo Settings.txt', copied in beside this installer: 1 Northern Lights, 2 One Laser, 3 No Plate Loader, 4 Sorted by Date. DataMaintenanceSpectroFlo rides along with the install and is known flaky - the runbook says retry it a few times. A green card here does NOT mean the room is done.

**install datamaintenance note**

> DataMaintenanceSpectroFlo is NOT a separate download - the biology runbook says it "installs with SpectroFlo", and no separate payload exists in any source folder. Its own words: "if it fails try a couple more times, sometimes it works most of the time it doesn't". There is nothing to automate here; the retry lives in the openPrompt so the tech sees it at exactly the right moment.

**install version note**

> Bumped 3.0.3 -> 3.3.0 on 2026-08-05 under the newest-first pilot policy; 3.3.0 came off [Lab Manager]'s USB, which carried both. WATCH THIS ONE: the biology runbook explicitly says 'run 3.0.3, not 2.2.0.4', and the stage-2 answers in 'SpectroFlo Settings.txt' (Northern Lights / 1 Laser / No Plate Loader / Sorted by Date) were written against 3.0.3's wizard. Cytek's 3.0.3 release notes also document a separate upgrade path per source version. If 3.3.0's wizard asks anything different, fall back to SpectroFlo_Setup_3.0.3.exe in the same folder - it is still staged.

**install settings are files**

> GOOD NEWS: all five wizard answers persist as FILES under C:\Program Files\Cytekbio\SpectroFlo, so they can be deployed the same way LabChart's licence is - install with defaults, then copy the real config over the top. Traced on this bench:
>   Configuration\1-Laser-B14.xml  <- instrument + laser choice. Only ONE config xml is installed, and which one depends on the instrument answers. It also carries HasPlateLoader="FALSE", so question 3 lives here too.
>   user.config                    <- IsExperimentFcsFileFolderOrganizedByDate=True (question 4)
>   SpectroFlo.exe.config          <- <add key="EnableWorklist" value="False"/> (question 5)
> All three are captured in Science\SpectroFlo\InstrumentConfig\ ready to become a companion card (autoFollow on SpectroFlo, same pattern as LabChartLicenseSci2Bio). NOT wired yet: it is only worth building once we know whether case (a) or (b) happens, and a config copy cannot rescue case (a) anyway.

**install NOT SILENT**

> CONFIRMED NOT SILENTLY INSTALLABLE - field test on a real science laptop, 2026-08-06. The FIRST thing the card produced was a 'Choose Directory For Extracted Files' prompt. That dialog does not belong to SpectroFlo at all: it is the bundled SQL Server Express SELF-EXTRACTOR (SQLEXPR_x64_ENU.exe) asking where to unpack. A setup.iss can only answer SpectroFlo's own InstallShield dialogs, so it can never suppress a nested third-party extractor. The response file IS still staged and correct for the four standard dialogs - it just cannot carry the install past this point.
> SECOND, INDEPENDENT PROBLEM: SpectroFlo's 'Instrument Configurations' screen is a CUSTOM InstallScript dialog, and InstallShield never records those. Even past the SQL prompt, the five lab settings would fall back to defaults - which are wrong on every count (wizard opens on Aurora / 3-Laser-V16-B14-R8-8-DAQ / Plate Loader YES / organise-by-date NO; the lab needs Northern Lights / 1 Laser / no plate loader / by date).
> TREAT THIS CARD AS ATTENDED. A tech clicks it through, once per laptop.

**install prereq idea unproven**

> AN ESCAPE ROUTE EXISTS BUT IS NOT PROVEN AND CARRIES A NASTY FAILURE MODE. SpectroFlo installs SQL Server 2019 Express as the named instance RAINBOWDB (registry: MSSQL15.RAINBOWDB) with LoginMode=2, i.e. MIXED authentication - so it logs in with a SQL username/password, not Windows auth. If SQL were pre-installed by its own prerequisite card, SpectroFlo would probably detect it and skip both the extractor and the prompt.
> WHY IT WAS NOT DONE: we know the instance name and the auth mode, but NOT the login and password SpectroFlo expects - they are not in SpectroFlo.exe.config (only boilerplate .NET client-services entries) and are presumably embedded in the app. Get that wrong and you get the worst outcome available: SpectroFlo installs silently, the card goes green, and it cannot reach its database - discovered by a student mid-class rather than by a tech at imaging time. A visible prompt is a better failure than a silent one.

**install ATTENDED ON PURPOSE**

> RUNS INTERACTIVELY, WITH NO SWITCHES. This is a deliberate reversal, 2026-08-06, after two field observations - and silent mode turned out to be WORSE than no silent mode at all.
> 
> WHAT WE TRIED: /s /f1"setup.iss" /f2"..." /SMS, with a response file recorded via /r.
> 
> WHAT ACTUALLY HAPPENED, in order:
>   1. The card first prompts 'Choose Directory For Extracted Files' - that dialog belongs to the BUNDLED SQL Server Express SELF-EXTRACTOR (SQLEXPR_x64_ENU.exe), which SpectroFlo launches internally. A setup.iss can only answer SpectroFlo's own InstallShield dialogs, never a nested third-party extractor, so no response file can ever suppress it.
>   2. WORSE: after answering it, SQL Server's OWN full setup UI opens - instance name, features, authentication mode, service accounts, the lot. Under an interactive run SpectroFlo drives SQL setup automatically and none of that is shown. The parameter-passing is evidently tied to dialog code that /s suppresses, so silent mode strips SpectroFlo of the ability to configure its own database and dumps a raw SQL wizard on the tech.
> 
> WHY THAT IS DANGEROUS, not merely annoying: SpectroFlo needs the instance named RAINBOWDB with LoginMode=2 (mixed auth) and a SQL login whose credentials are embedded in the app and unknown to us. A tech completing that wizard by hand will almost certainly produce an installation SpectroFlo cannot connect to - and it will look successful until someone opens the app.
> 
> So: no switches. The installer behaves exactly as it did when the response file was recorded - SQL Express installs itself correctly and unattended, and the tech answers only SpectroFlo's own questions. setup.iss is kept in the payload folder as evidence of what was tried; it is NOT used.

**install reverted to 303**

> REVERTED 3.3.0 -> 3.0.3 on 2026-08-06. 3.3.0 was only ever chosen under the newest-first pilot policy; 3.0.3 is what the biology runbook actually specifies - 'First stage install v3.0.3 ... (run 3.0.3, not 2.2.0.4)' - and it is the version last year's cart was built with.
> 
> 3.3.0 diverged from the documentation twice:
>   1. It added a FIFTH Instrument Configurations question (Worklist / 21 CFR Part 11) that [Lab Manager]'s four documented answers do not cover.
>   2. It is the version that failed on 10108LAB31-01, where SQL Server Express rejected the vendor's sa password as not meeting the machine's password-complexity policy.
> 
> HONEST CAVEAT - this may NOT fix the password failure. SQL Server validates the sa password against the Windows policy in EVERY version (CHECK_POLICY, via NetValidatePasswordPolicy), so 3.0.3 only helps if Cytek happened to use a stronger password in that build. It is worth one attempt because 3.0.3 is the documented version regardless. The two builds do differ substantially - 3.0.3 is 575 MB against 3.3.0's 447 MB - which suggests a different bundled SQL Express, but both installers are fully compressed so that could not be confirmed without running them.
> 3.3.0 stays staged alongside for a swap back.

**install second stage is a dongle**

> SECOND STAGE = A USB SECURITY DONGLE (2026-08-06). The runbook line 'need [Lab Manager]'s USB drive for second stage' is not about copying files at all - it is a hardware licence dongle that must be present for SpectroFlo to run. Common for instrument software.
> 
> WHAT THIS MEANS FOR DEPLOYMENT: nothing can be staged, copied or automated for stage 2. There is no file to put on a stick. Either the dongle is plugged into a given laptop or SpectroFlo is limited/non-functional on it. That is a hardware-logistics question for [Lab Manager], not an installer problem - and it is worth asking whether all 31 laptops are meant to run SpectroFlo at all, or only the few that get a dongle.
> 
> Two earlier notes in this card were wrong about this and have been deleted: one claimed the second stage was just the Instrument Configurations screen, the other that it was unresolved. Recording the correction so the wrong versions do not get half-remembered.

**detect note**

> method:path on the EXE, not method:folder on the directory - changed 2026-08-06 after a field failure. Folder-detect reported SpectroFlo INSTALLED on a laptop where a failed 3.3.0 attempt had left an empty 'Cytekbio\SpectroFlo' folder behind. The card was green, the app was not there, and the config card then refused to run because it could not find SpectroFlo.exe - a confusing pair of contradictory cards. Requiring the executable makes a leftover folder harmless.
> FOUR PATHS because the install location is VERSION-DEPENDENT: 3.3.0 uses 'Cytekbio', older builds used 'Cytek Biosciences', and the labs are now on 3.0.3 whose folder has not been confirmed. Listing both shapes in both Program Files roots means the card is right either way.
