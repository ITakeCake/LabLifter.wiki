# Human steps

LabLifter automates everything that can be automated and stays honestly amber for the rest. These are the cards that still need a person, and exactly what the person has to do.

## Attended installers

5 of 81 cards are attended on purpose, because the vendor has no working silent mode.

* [LabChart](LabChart), shown as Interactive (licence key).
* [LtLabStation](LtLabStation), shown as Interactive (licence).
* [NIELVIS](NIELVIS), shown as Interactive (NI wizard).
* [SpectroFlo](SpectroFlo), shown as Attended Install.
* [Wireshark](Wireshark), shown as Interactive (bundled Npcap wizard).

## First launch gate

Some applications are not finished when the installer exits. They need one manual launch before they count as working, so the card stays amber until that happens.

| Card | Prompt or behaviour |
|---|---|
| [ArduinoIDE](ArduinoIDE) | Did you open Arduino IDE and let it finish downloading its board dependencies/cores? (needs internet) |
| [LTSpice](LTSpice) | Did you open LTSpice and let it check for updates on launch? (needs internet) |
| [LabChart](LabChart) | LabChart needs its registration typed once - in the window that just opened. You are seeing this because this room has NO licence card, or it is the FIRST laptop of a cart whose licence has not been harvested yet.

For THIS laptop:

{REGISTRATION}

Click Yes once LabChart has accepted it. |
| [LabCourse](LabCourse) | Did you open a few lessons from the AD Instruments desktop folder in Lt LabStation to confirm they load? (content lives at C:\AD Instruments) |
| [LoggerPro](LoggerPro) | Open Logger Pro and confirm it starts. Then check C:\Program Files (x86)\Vernier Software & Technology\ and note WHICH Logger Pro versions are present - the wrapper also writes this into loggerpro-<PC>.log.
WHY WE ARE ASKING: SCI 1 111's runbook re-runs the 3.11 base installer after the update because 'they want both versions', and nobody has ever confirmed what that actually leaves behind - two installs side by side, or one downgraded. Your answer settles it.
An 'installation failed' message during the install is EXPECTED per the runbook and does not mean it failed. |
| [Logisim](Logisim) | Opens automatically for a visual check. No dialog, no amber gate. |
| [MATLAB](MATLAB) | Opens automatically for a visual check. No dialog, no amber gate. |
| [Printers](Printers) | Open Settings > Bluetooth & devices > Printers & scanners and confirm the room's printers are listed. Expected for SCI 1 111: SCI 112, SCI 2 347 and SCI 2 345.
If they are MISSING, that is usually the print server being unreachable from the imaging bench rather than a bad script - re-run this card once the laptop is on the room's network. The log (printers-<PC>.log on the drive) names exactly which queue failed.
Detection can only see the StartUp script, not the queues, so this answer is the only real confirmation. |
| [QuantStudio](QuantStudio) | QuantStudio installs silently via a recorded response file. NOTE: its wizard dialogs may briefly appear and auto-answer themselves - that is the response file being replayed, NOT a prompt waiting for you; clicking them does nothing. Check %TEMP%\QuantStudio-silent.log says ResultCode=0, then open QuantStudio once. Did it install and open? |
| [RStudio](RStudio) | Did you open RStudio and confirm it finds the R installation? |
| [RavenLite](RavenLite) | Did you confirm Raven Lite opens and is registered? (the wrapper copies RavenLiteRegistration in, but verify it took) |
| [SpectroFlo](SpectroFlo) | SpectroFlo is an ATTENDED install - it cannot be made silent. Click it through. Two things to get right:
(1) When it asks where to extract SQL files, use C:\Temp\SpectroFlo-SQLEXPR - a machine-level path, NOT one under your own user profile.
(2) On the "Instrument Configurations" screen the defaults are WRONG on all four. Set: Northern Lights / 1 Laser / Plate Loader = No / Organised by Date = Yes. On 3.0.3 a fifth Worklist question should NOT appear - tell the admin if it does, it means the wrong build ran.
If SQL Server Setup opens its own wizard, or says the password does not meet strong password requirements, STOP - that is the domain password policy, not something to fix by hand.
STAGE 2 IS UNRESOLVED: the runbook says it needs [Lab Manager] USB drive, and we have never seen that drive. Answering the four settings above may be all it means, but nobody has confirmed it. Expect 10-20 minutes. Did stage 1 install and open? |
