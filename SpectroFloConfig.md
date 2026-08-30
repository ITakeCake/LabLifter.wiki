# SpectroFlo Instrument Config (bio cart)

Catalog key: `SpectroFloConfig`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `filematch` |
| Expected size on disk | 1 MB |
| Requires first | [SpectroFlo](SpectroFlo) |
| Install order override | 95 |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\SpectroFlo\Apply-InstrumentConfig.bat
```

Companion card. Installing [SpectroFlo](SpectroFlo) from its own card, not just from Install All, automatically queues this one too.

## Detection

Byte compares a deployed file against the source payload, so an edited or stale copy reads as broken rather than installed.

Compared against payload: `Science\SpectroFlo\InstrumentConfig`

Compared destinations:

* `C:\Program Files\Cytekbio\SpectroFlo`
* `C:\Program Files (x86)\Cytekbio\SpectroFlo`
* `C:\Program Files\Cytek Biosciences\SpectroFlo`
* `C:\Program Files (x86)\Cytek Biosciences\SpectroFlo`

## Human steps

* Prompt shown to the technician: Applies the correct SpectroFlo instrument configuration. Safe to run any time - it is idempotent, and it removes any stray instrument config the wizard left behind. NOTE it does NOT control "organise by date" - SpectroFlo rewrites that setting itself, so question 4 must be answered correctly during the install. Did SpectroFlo open without the instrument-service error?

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> WHY THIS CARD EXISTS. SpectroFlo cannot be installed silently (see the SpectroFlo card's _NOT_SILENT), so a tech clicks it through on every laptop - and the Instrument Configurations screen defaults are WRONG on all four documented settings. Rather than trust 31 people to change four radio buttons correctly, this copies the known-good config over the top afterwards. The tech can accept every default and still end up correct.
> Captured 2026-08-06 from a machine configured to SpectroFlo Settings.txt:
>   Configuration\1-Laser-B14.xml  instrument + lasers, and HasPlateLoader="FALSE"
> BOTH OF THE FILES THAT USED TO SIT HERE WERE REMOVED FROM THE MANAGED SET on 2026-08-06 - user.config (the app rewrites it on exit) and SpectroFlo.exe.config (deploying it BROKE SpectroFlo outright). See _user_config_excluded and _exe_config_excluded.
> autoFollow means installing SpectroFlo from its own card pulls this in automatically, so it cannot be forgotten.

**install verify**

> After a real run: open C:\Program Files\Cytekbio\SpectroFlo\Configuration\ and confirm 1-Laser-B14.xml is present and is the ONLY xml; open SpectroFlo and check the instrument reads as Northern Lights, 1 laser, no plate loader.

**install role now**

> ROLE CHANGED 2026-08-06: SpectroFlo is now an attended install, so a tech SHOULD be setting the five instrument answers correctly during the wizard. This card is therefore a SAFETY NET, not the primary mechanism - it silently corrects the settings if someone clicked Next through the Instrument Configurations screen and accepted the wrong defaults. Keep it: on a 31-laptop cart, someone will.

**install why scripted not copy**

> CHANGED FROM method:copy TO A SCRIPT, 2026-08-06, after a field test proved copy was not enough.
> 
> WHAT HAPPENED on 10108LAB31-01: the wizard was deliberately answered the Instrument Configurations wizard WRONGLY, then let this card run. The card copied the right files and went green - correctly, they genuinely were byte-identical - but SpectroFlo still failed to launch with 'Fail to start instrument service'.
> 
> CORRECTION, 2026-08-06 (later the same day): the duplicate-xml theory below explains the DUPLICATE, but it was almost certainly NOT the cause of that error message. The real cause was this card deploying a 3.3.0 SpectroFlo.exe.config onto a 3.0.3 install, which stripped UseLocalInstrumentServices=true - see _exe_config_excluded. The replace-not-overlay behaviour described below is still correct and worth keeping; just do not credit it with having fixed the instrument-service error, because it did not.
> 
> THE CAUSE: LabDeploy's copy method is ADDITIVE and never deletes at the destination (a deliberate safety rule - a wrong destination running unattended could wipe the wrong folder). SpectroFlo had written its OWN instrument xml from the wrong answers, and the copy ADDED ours beside it. Two instrument configs in Configuration\, and the instrument service cannot resolve which machine it is meant to be.
> 
> Apply-InstrumentConfig.ps1 therefore REPLACES rather than overlays. Its safety rules, all tested:
>   * refuses unless SpectroFlo.exe is actually present (exit 1)
>   * refuses unless EXACTLY ONE instrument xml is staged - ambiguity means do nothing (exit 2)
>   * strays are MOVED to Configuration-replaced-<timestamp>\, never hard-deleted
>   * scope is Configuration\*.xml only, non-recursive, nothing else touched
>   * verifies the end state by hash and that exactly one xml remains, failing loudly otherwise (exit 3)
>   * idempotent - re-running on a correct machine changes nothing
> The keeper filename is READ FROM THE STAGED FOLDER, not hardcoded, so switching instrument means replacing the staged xml and nothing else.

**install self healing**

> autoFollow means ANY SpectroFlo install or reinstall re-runs this automatically, so a stray config introduced by a later manual reinstall gets cleaned without anyone remembering to do it.

**install user config excluded**

> user.config was REMOVED from the managed set 2026-08-06, after watching SpectroFlo overwrite it.
> Observed on the bench: the card copied user.config with OrganizedByDate=True at 11:21; SpectroFlo was opened and closed at 13:11; by 13:12 the app had rewritten the file back to false and added elements our copy never had (568 -> 653 bytes). SpectroFlo OWNS that file and rewrites it from its own in-memory settings on exit.
> Leaving it managed would have been actively harmful: detection is a byte-for-byte match, so the card would flip RED the first time anyone opened SpectroFlo and stay red on every laptop forever - reporting normal app behaviour as drift, and training people to ignore red cards.
> STILL MANAGED: the instrument xml only, under Configuration-Laser-B14.xml and SpectroFlo.exe.config.
> CONSEQUENCE: 'Sorted by Date' (runbook question 4) CANNOT be fixed after the fact. It must be answered correctly in the wizard - see the card's openPrompt. The old copy of user.config is kept under Science\SpectroFlo\_not-managed\ with a full explanation.

**install exe config excluded**

> SpectroFlo.exe.config was REMOVED from the managed set 2026-08-06, after it was PROVEN to be the cause of "Fail to start instrument service". THIS CARD WAS BREAKING SPECTROFLO.
> 
> PROOF, from SpectroFlo ApplicationLog on DEV-DESKTOP. 3.0.3 installed and launched fine TWICE, then this card ran, and every launch after it failed:
>   15:37:37  Application Startup. Version: 3.0.3(11292021)   fine
>   15:37:48  Application Startup. Version: 3.0.3(11292021)   fine
>   15:38:11  this card runs - "copied 2 config file(s) into place"
>   15:38:57  Application Startup. Version: 3.3.0(12282023)   BROKEN
> 
> WHY. The staged copy was captured from the bench earlier that same day, while SpectroFlo 3.3.0 was installed on it. SpectroFlo.exe.config is VERSION-SPECIFIC VENDOR PLUMBING, not a settings file. Diffed against the pristine file extracted from the cached MSI, 3.3.0s config is SMALLER (12163 vs 14557 bytes) because it DROPS seven keys 3.0.3 requires:
>     UseLocalInstrumentServices       true  -> ABSENT
>     ShowInstrumentServiceCMDWindow   true  -> ABSENT
>     DatabaseMigrationEnabled         true  -> ABSENT
>     AnalysisApi                      Rainbow.Analysis.AnalysisController -> ABSENT
>     SkipLoginPassword                true  -> ABSENT
>     DAQDelayTime / IsDebugMode             -> ABSENT
>   plus SoftwareVersion 3.0.3->3.3.0 and SoftwareBuild 11292021->12282023.
> UseLocalInstrumentServices=true is literally what tells SpectroFlo to start a LOCAL instrument service. Strip it and the app cannot start one - that is the error text, verbatim.
> DatabaseMigrationEnabled=true is a strong suspect for the separate "no database" failure on 10108LAB31-01 the same day, which was chased for hours as a SQL Server / domain password-policy problem and may never have been one.
> 
> THE PUNCHLINE: the ONLY reason this file was ever managed was to force EnableWorklist=false (runbook question 5). Pristine 3.0.3 ALREADY ships EnableWorklist=false. Deploying it bought nothing and cost a working install.
> 
> RULE THIS ESTABLISHES: never deploy a vendors application config across versions. Only deploy files that hold OUR settings and nothing else. Configuration\\1-Laser-B14.xml qualifies; SpectroFlo.exe.config does not.
> 
> RECOVERY for a machine this already damaged: copy Science\\SpectroFlo\\_not-managed\\SpectroFlo.exe.config.PRISTINE-3.0.3 over C:\\Program Files\\Cytekbio\\SpectroFlo\\SpectroFlo.exe.config. That file is 3.0.3 ONLY. To spot a damaged machine, read the Application Startup version in C:\\CytekbioExport\\ApplicationLog_<MM YYYY>.txt - registry saying 3.0.3 while the log says 3.3.0 means this bug hit it.

**detect note**

> destinationS (plural) because SpectroFlo's install folder is version-dependent - the engine takes the first candidate that exists. This ALSO fixes a bug introduced the same day: when this card changed from method:copy to a script, install.destination was removed, and filematch inherits its destination from there - so it silently had nothing to compare and the card read red no matter what. Detection now stands on its own rather than borrowing from the install block.
> What it verifies is unchanged: every staged config file must be byte-identical on the machine (as of 2026-08-06 the managed set is ONE file: the instrument xml), so a drifted or defaulted config reads RED and names the offending file.

**detect sourceSub note**

> sourceSub is stated EXPLICITLY because this card's install.sourceSub now points at Apply-InstrumentConfig.bat (the repair script), not at the config folder. filematch falls back to install.sourceSub when detect does not name one, so without this it was comparing against the .bat file and reporting a nonsense 'missing: ' with a blank filename. Caught by testing detection locally after the method change - the card looked plausibly red for the wrong reason.
