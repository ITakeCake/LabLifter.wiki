# QuantStudio Design & Analysis

Catalog key: `QuantStudio`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent (unverified) |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 900 MB |
| First launch tracked | yes |
| Desktop shortcut | QuantStudio Design and Analysis, strict name checking |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\QuantStudio\QuantStudio-Desktop-1.5.2-setup.exe
```

Arguments:

```
/s /f1"{source}\Science\QuantStudio\setup.iss" /f2"%TEMP%\QuantStudio-silent.log" /SMS
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files (x86)\Applied Biosystems\QuantStudio Design & Analysis Software`

Fallback search: if none of the paths hit, Program Files is searched recursively for `QuantStudio.exe`.

## Human steps

* The card stays amber until the application has been opened once. This is the first launch gate.
* Prompt shown to the technician: QuantStudio installs silently via a recorded response file. NOTE: its wizard dialogs may briefly appear and auto-answer themselves - that is the response file being replayed, NOT a prompt waiting for you; clicking them does nothing. Check %TEMP%\QuantStudio-silent.log says ResultCode=0, then open QuantStudio once. Did it install and open?

## Shortcut

* Desktop icon name: `QuantStudio Design and Analysis`
* Target: `bin\QuantStudio.exe`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcutName note**

> The installer's own icon is named 'QuantStudio<TM> Design & Analysis Software' - it contains a literal trademark character. Setting shortcutName makes the shortcut engine STRICT, so it renames that icon to this plain-ASCII name. Deliberate: the repo forbids literal non-ASCII in source, and a predictable ASCII name is what Verify Shortcuts can reason about.

**install note**

> STAGED 2026-08-04 from 'Desktop\installer stuff\QuantStudio_Desktop_I44B05_01142021.0749'. Version verified 1.5.2 from the binary, matching the sheet. ARGUMENTS ARE INFERRED, NOT DOCUMENTED: the binary is confirmed InstallShield (strings show 'InstallShield'), and /s /v"/qn" is the standard InstallShield-over-MSI form, but Thermo Fisher publishes no silent-install guidance for this product. Their 'Command-Line Application User Guide' is about automating experiment templates AFTER install, not installing. Flagged needsOpen until a tech confirms it on a real machine.

**install silent fix**

> FIXED 2026-08-06 with a recorded response file. QuantStudio is an InstallShield INSTALLSCRIPT project, not a Basic MSI: /s means 'replay setup.iss', NOT 'be quiet'. The old '/s /v"/qn REBOOT=ReallySuppress"' was Basic-MSI syntax, so the installer exited 0, churned ~800 MB unpacking itself, then hit ISEvent OnAbort and left setup.log saying ResultCode=-3 ('required data not found in the setup.iss file'). LabDeploy reported E24 and it read like a detection bug.
> setup.iss was recorded with 'setup.exe /r /f1<path>' walking the wizard once: 6 dialogs, SetupType Result=301 (Complete), and bOpt1=0/bOpt2=0 so the finish dialog does NOT launch the app - important when this replays unattended across a cart.
> /f2 points at %TEMP% ON PURPOSE: with no /f2 the installer writes setup.log NEXT TO ITSELF, i.e. onto the USB payload folder. cmd.exe expands %TEMP% because the engine launches exe installers through cmd /c. {source} is expanded by the engine to this drive's LabDeploy-InstallerSources.

**install iss is fresh install only**

> THE RESPONSE FILE RECORDS A FIRST-INSTALL DIALOG SEQUENCE (SdWelcome -> SdLicense2Rtf -> SetupType -> ... -> SdFinish). On a machine that ALREADY has QuantStudio, InstallShield shows maintenance dialogs (SdWelcomeMaint) instead, the recorded order no longer matches, and a replay can fail with -12 'dialogs are out of order' or take an unintended maintenance action. That is fine for imaging - lab machines are always fresh - but do NOT test this card by re-running it on a machine that has QuantStudio already. Check %TEMP%\QuantStudio-silent.log for ResultCode=0 after a real run.

**install sms note**

> ADDED /SMS 2026-08-06 after the first real unattended run. WITHOUT IT the install SUCCEEDS but LabDeploy reports success too early, and a tech who opens the app immediately gets an error. Evidence from that run: cmd.exe exited at 10:55:17, three seconds in; detection saw the part-created folder and logged install.verified at 10:55:32; the installer own log shows it did not reach OnEnd until 10:56:00 - so the card went green 28 seconds before the install finished. InstallShield setup.exe detaches and returns immediately by design; /SMS is its documented switch to hold setup.exe open until the installation is genuinely complete. With it, process_exited fires after the real end and detection is honest. Note LabDeploy verify-retry masked this into a PASS (detected on attempt 3 of 5), which is why it looked fine in the log while the app was still broken.

**detect note**

> VERIFIED 2026-08-06 against a real completed install, not guessed. The program lives under Program Files (x86)\Applied Biosystems\..., and its launcher is bin\QuantStudio.exe (only 130 KB - the app itself is Eclipse-based, so do NOT switch searchExe to the biggest exe, which is eclipse\eclipse.exe). Target confirmed by reading the vendor's own Public Desktop shortcut. NOTE: C:\Applied Biosystems\ also exists but holds only AppData, User Files and Registry - it is NOT the install directory, and an earlier guess that pointed there would have been wrong even though the folder is real.
