# MATLAB Lab Defaults (UNIV)

Catalog key: `MatlabLabDefaults`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Config Copy |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `filematch` |
| Expected size on disk | 1 MB |
| Requires first | [MATLAB](MATLAB) |
| Install order override | 101 |
| Desktop shortcut | none, by design |
| Counts toward fleet health | no |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
MatlabImage\deploy-univ-lab.bat
```

## Detection

Byte compares a deployed file against the source payload, so an edited or stale copy reads as broken rather than installed.

Compared against payload: `MatlabImage\univ_lab\local`

Compared destinations:

* `C:\Program Files\MATLAB\R2026a\toolbox\local`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**excludeFromFleetHealth note**

> 2026-08-18: this card must never colour the fleet map. It is a per-user MATLAB preference refresh, so a machine that has not had the latest package re-applied is not a broken machine - but 19 ENG boxes were showing YELLOW purely because of it, which buries the machines that genuinely need attention. The card still goes RED on the Deploy tab, still lists in the machine inspector and the CSV, and still feeds the recheck queue; it is only removed from the tile colour and the room percentage. When it is missing or errored the machine's row says 'not counted toward health: MatlabLabDefaults' instead.

**why**

> Per-user folder redirects (userpath, Simulink cache/codegen, initial working folder) applied at every MATLAB launch by toolbox\local\univ_lab_defaults.m + sl_customization.m. The MATLAB card deploys them at install time; THIS card exists to refresh already-imaged machines when the package changes - v3 (2026-08-12) added the VERIFIED matlab.workingfolder write that finally makes MATLAB open in %USERPROFILE%\MATLAB\Projects instead of network Documents. Field-proven on 10101LAB34-35: userpath + Simulink halves worked, initial-working-folder was dead because the setting lives in a HIDDEN settings group no name-search could see; the key was recovered by pref-snapshot diff.

**install installOrder note**

> Dead last, right after MatlabArduino(100): it touches MATLAB's toolbox\local, so MATLAB(90) must already be on disk in a batch.

**install note**

> Runs install-matlab.bat's :deploy steps WITHOUT the MathWorks installer - copies univ_lab\local\* into every R20* toolbox\local, appends the fenced matlabrc block if absent (idempotent, backed up), never clobbers a non-UNIV sl_customization.m (drops UNIV-MERGE-NEEDED.txt instead, which keeps the card red - correctly - until merged by hand).

**detect note**

> univ_lab\local\ holds EXACTLY the files deployed verbatim into toolbox\local, so filematch answers 'would the deploy still change anything?'. A machine with the v2 (pre-workingfolder) files goes honestly red. matlabrc_append.txt deliberately lives OUTSIDE local\ - it is appended into matlabrc.m, never copied, so it must not be part of the byte-compare.
