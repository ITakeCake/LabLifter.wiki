# ADInstruments LabChart

Catalog key: `LabChart`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Interactive (licence key) |
| Install method | `msi` |
| Version | 8.1.31 |
| Runs silently | no, attended by design |
| Detection method | `folder` |
| Expected size on disk | 400 MB |
| Required by | [LabChartAddOns](LabChartAddOns), [LabChartLicenseSci1](LabChartLicenseSci1), [LabChartLicenseSci2Bio](LabChartLicenseSci2Bio) |
| First launch tracked | yes |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Science\labchart\LabChart_8.1.31.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1
```

Installing this card also queues: [LabChartLicenseSci1](LabChartLicenseSci1), [LabChartLicenseSci2Bio](LabChartLicenseSci2Bio).

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\ADInstruments\LabChart8`
* `C:\Program Files (x86)\ADInstruments\LabChart8`

Fallback search: if none of the paths hit, Program Files is searched recursively for `LabChart8.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: LabChart needs its registration typed once - in the window that just opened. You are seeing this because this room has NO licence card, or it is the FIRST laptop of a cart whose licence has not been harvested yet.

For THIS laptop:

{REGISTRATION}

Click Yes once LabChart has accepted it.
* This prompt does not self dismiss. It waits for a human.
* The first launch gate is skipped when any of these cards is in the room and is queued or already installed: [LabChartLicenseSci2Bio](LabChartLicenseSci2Bio), [LabChartLicenseSci1](LabChartLicenseSci1).
* This installer is attended on purpose. The vendor has no working silent mode.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**registration conflict**

> NAME CONFLICT, unresolved 2026-08-05. "labchart lic.txt" says Name: Labtechs / Organization: UNIV / License Code: {{LABCHART_SCI_CODE}}. The biology runbook ("README - Instructions 2025.txt") instead says to type name: [Lab Manager], Org: UNIV, and to take the code from license.txt. The CODE is the same either way; only the Name field differs. The prompt uses Labtechs because the lic.txt is the file the code itself comes from and it is what SCI-1 used. If ADInstruments ties activation to the name, the bio rooms may want [Lab Manager] instead - ask her before imaging the cart.

**openPromptNoTimeout note**

> Added 2026-08-05. LabChart is the only card whose prompt hands the tech an actual LICENCE KEY to type, and the shared 30s countdown was wrong for it: the one screen carrying the code vanished mid-typing, and a timeout there is not a harmless ask-me-later. This prompt now waits indefinitely and closes only when answered. COST, accepted deliberately: the install queue runs on the UI thread, so this WILL hold an Install All until somebody answers - do not copy this flag onto ordinary confirmations. The card ... menu has Show setup prompt to bring the same dialog back if it is dismissed by accident.

**needsOpenSatisfiedBy note**

> Names the licence cards that make the typing prompt unnecessary. When one of them is in the room AND is queued or already installed, the post-install prompt is skipped and LabChart is marked confirmed - because the .ADICfg copy does the job the prompt was asking a human to do. Rooms with NO licence card (SCI2-349 today, and SCI-1 until its scope is harvested) still prompt exactly as before, which is correct: there is nothing else to license them. Both scope cards are listed and only the one present in a given room can match, so a bio laptop can never be satisfied by SCI-1's licence or vice versa.

**install note**

> License must be entered at first launch - see 'labchart lic.txt' next to the MSI Manual-step prompt restored 2026-07-27 from last year's SCI-1 runbook. Needs the licence key entered in its wizard - see labchart lic.txt.

**install qn note**

> Arguments made EXPLICIT 2026-08-04. This card previously set none, so the engine's msi default already ran it as '/i "..." /qn /norestart' - it was silent by accident, not by decision, and one added argument would have silently dropped the /qn. ALLUSERS=1 is the actual change, matching JASP and XMALab so it lands machine-wide rather than per-user.

**install license deploy**

> ADInstruments documents a way to skip the per-machine key entry entirely: activate LabChart ONCE, then copy 'Application Configuration.ADICfg' from C:\ProgramData\ADInstruments\LabChart8\ onto every other machine at the same path - they then open without ever asking for a code. That is strictly better than the runbook's 'launch it and type the key on each laptop' (name: [Lab Manager], Org: UNIV). NOT implemented here: it needs one activated reference machine to harvest the file from. Do that once and this card can drop needsOpen for good.

**install version note**

> 8.1.31 over 8.1.5 is a deliberate call, 2026-08-05. MSI ProductVersion reads 8.1.31400, ProductCode {C6BA1D23-3614-493F-87AB-78CEC14D9932}. LabChart_8.1.5.msi stays on disk next to this one as rollback - swap sourceSub back if 8.1.31 misbehaves in the field.
