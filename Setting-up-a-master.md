# Setting up a master

LabLifter has two faces, and one folder decides which one you get.

A **field machine** shows only the Deploy tab and Settings. That is what a technician needs at a lab bench, and it is what you get from a plain clone.

A **master** additionally shows the Deployment Tracker, Assign, Layout Designer, Config, Sticks, and Add App tabs. That is where you plan the fleet, cut sticks, and see what every machine reports.

The switch is a single check at startup: does `C:\LabDeployMaster` exist. If it does, this PC is the master. If it does not, the master tabs are not hidden behind a warning, they simply are not there, with nothing on screen to explain why. That surprises people, so it is worth stating plainly before anything else.

## A note on the name

The tool is LabLifter. Its on disk names are LabDeploy, and that is on purpose, not a leftover.

The master folder `C:\LabDeployMaster`, the stick folder `LabDeployment\`, the log prefix `LabDeploy_*.log`, the `LABDEPLOY` volume label, and `Deploy-LabGUI.ps1` are the wire format. Sticks in the field, logs already collected, and the master store all speak it. Renaming them would strand every stick and every log that exists today, for no functional gain. Read LabDeploy as the engine, LabLifter as the product.


## The fast way

The repository ships a script that does the whole job:

```
powershell -ExecutionPolicy Bypass -File gui\scripts\Setup-DevMachine.ps1
```

It copies the working tree to local disk, because running from a USB stick is slow. It creates `C:\LabDeployMaster` and restores a master store into it, so the Deployment Tracker has real machines to draw instead of an empty map. It repoints `stagingRoot` at this machine, so nothing quietly writes to a path that exists only on the original master. Then it parses the GUI and runs the headless test suites to prove the result works.

Useful switches:

| Switch | Effect |
|---|---|
| `-Destination <path>` | Where to put the working tree. Defaults to a folder on your Desktop. |
| `-StagingRoot <path>` | Where sticks are mirrored from on this PC. |
| `-MasterSnapshot <path>` | A folder holding `logs\` and `sticks.json` to restore. Auto detected beside the script. |
| `-NoMaster` | Skip creating `C:\LabDeployMaster`. You get the field face. |
| `-SkipTests` | Do not run the suites at the end. |
| `-Force` | Allow a non empty destination. |

It refuses to overwrite a non empty destination without `-Force`, and it never modifies the source tree.

It deliberately does **not** copy the installer payload, which is tens of gigabytes. Every user interface, config, rules, fleet, and test path works without it. Only actually installing an application needs it, and that fails cleanly with E21, source missing.

## The manual way

If you would rather do it by hand, the whole requirement is one folder:

```
mkdir C:\LabDeployMaster
```

Restart the GUI and the master tabs appear. Everything else has a working default and is created on first use.

To put the master store somewhere other than `C:\`, set the environment variable `LABDEPLOY_MASTER_ROOT` to the path you want. The GUI reads it at startup and treats that folder as the master root.

## master-config.json

The master's own settings live in `C:\LabDeployMaster\master-config.json`. It is created automatically the first time the GUI runs as a master. These keys are read from it:

| Key | Meaning | Default |
|---|---|---|
| `stagingRoot` | The folder sticks are mirrored from. This is the source of truth for what a stick carries. | `C:\Users\admin\Desktop\LabDeploy-Flash-Staging` |
| `hideUnknownMachines` | Whether the Deployment Tracker hides machines it has never seen report. | `true` |
| `limitVendorLogs` | Whether to cap the vendor installer logs kept in the master store. It deletes files, so it is off unless you turn it on. | `false` |

These are master state on purpose. They govern this machine's disk, so they are kept out of `gui-settings.json`, which is the per drive preferences file that rides on every stick. Putting the master's disk policy on fifteen USB sticks would be wrong.

**Set `stagingRoot` before cutting any sticks.** It is the one value whose default will not match your machine.

## What lives in the master root

You do not create any of these by hand. They appear as the tool is used, and knowing what they are makes the folder readable.

| Path | What it is |
|---|---|
| `logs\` | Every session log collected from every stick. This is the raw material the Deployment Tracker folds into per machine state. |
| `master-config.json` | The settings above. |
| `sticks.json` | Per stick record of when each USB was last seen. |
| `stick-slots.json` | Which slot number and scope each stick holds. A stick with no saved scope would receive the whole catalog, so the tool refuses to initialise one if this cannot be written. |
| `fleet-marks.json` | Human assertions about machines, as opposed to machine reports. |
| `fleet-export.csv` | The whole fleet rollup, written by the export button. |
| `fleet.html` | A read only copy of the Deployment Tracker that can live elsewhere. |
| `prints\` | Generated PDF checklists. |
| `bitlocker-keys.txt` | Recovery keys filed when sticks are trusted on this master. |
| `payload-sizes.json` | Measured payload sizes, used for progress estimates. |
| `archive\` | Year end archives. |

## The staging tree

Staging is what sticks are cut from, and it is a different folder from the one you edit code in. That separation exists because it was once a real problem: the working tree and the stick source drifted, and sticks shipped stale builds.

Inside `stagingRoot` the tool expects:

```
<stagingRoot>\LabDeployment\LabDeploy\      the tool, config, scripts
<stagingRoot>\LabDeployment\...             the installer payload
```

To move your edits from the working tree into staging, use the promote script rather than copying by hand:

```
powershell -File gui\scripts\Promote-ToStaging.ps1 -DryRun
powershell -File gui\scripts\Promote-ToStaging.ps1
```

It copies exactly the files a stick should carry, from an allow list. A blanket mirror is not safe, because the working tree also holds hand made config backups, scratch text files, design mockups and bench manifests that must never reach a lab machine. It refuses to promote a `Deploy-LabGUI.ps1` that does not parse, backs up the previous script in staging, never deletes anything, and leaves staging's own `gui-settings.json` alone because that is per stick field data. Always run `-DryRun` first.

## Cutting sticks

Prepare each stick once, then sync it as often as you like.

```
powershell -File gui\scripts\Initialize-NewStick.ps1 -Number 2
```

Initialising formats the drive, so the script refuses to guess. It acts only when exactly one unprepared stick is attached, and ignores sticks that already carry a `LABDEPLOY` label. The target must be removable, on the USB bus, not the system disk, not boot, and not system. Work one stick at a time, plugging the next in while the previous stays connected, so the physical sticker and the Windows label can never drift apart.

Once every stick is named, drive letters stop mattering, because the volume label is the identity. Sync them from the GUI's Sticks tab, or from the command line:

```
powershell -File gui\scripts\Sync-AllSticks.ps1
powershell -File gui\scripts\Sync-Stick.ps1 -DriveLetter E
```

Both verify the result file by file afterwards. That is not belt and braces. On one stick robocopy exited zero and the byte totals matched at 54 GB, yet a 796 byte resource file had failed to copy. At that scale a missing sub kilobyte file is invisible in the summary, so exit code zero is not proof of a complete copy.

Field data on a stick is never touched by a sync. Its own logs, `gui-settings.json`, and `drive-id.txt` are excluded from both the copy and the deletion, and the mirror is scoped to the `LabDeployment` folder so the drive root is left alone.

The GUI syncs up to four sticks at once, each as its own robocopy process. The command line script defaults to two. Raising either past the number of physical USB controllers buys nothing, since sticks on one master share bandwidth.

## Optional pieces

None of these block a working master.

**Telemetry.** `gui/config/telemetry.json` points at the companion LabBoard worker. While the URL still contains `REPLACE`, every push is a safe no operation, so a master works fully offline until you choose otherwise. Set `enabled` to false to turn telemetry off fleet wide through a config edit and a stick sync, with no code change.

**Licence codes.** Copy `gui/config/licences.example.json` to `licences.json` and fill in real codes. That file is excluded from git but not from the stick mirror, so sticks carry it and the repository never does. Cards reference codes as placeholders that are resolved at install time.

**BitLocker.** The Sticks tab can trust encrypted sticks on this master so they stop prompting for a password here, while lab machines still prompt, which is the point. It files each stick's recovery key into the master root. It needs this machine's C drive to be encrypted.

## Checking it worked

1. Launch `gui\Launch.bat`. You should see Deployment Tracker, Assign, Layout Designer, Config, Sticks and Add App alongside Deploy and Settings.
2. Open `C:\LabDeployMaster\master-config.json` and confirm `stagingRoot` points somewhere on this machine that actually exists.
3. Run the config suite, which validates the catalog and the room and building rules against the real config files:

   ```
   powershell -File gui\tests\test-configlint.ps1
   ```

If the master tabs are missing, the folder does not exist or is not readable. That is the only cause.

## Turning a master back into a field machine

Rename or remove `C:\LabDeployMaster`, or clear `LABDEPLOY_MASTER_ROOT`, and restart the GUI. Nothing else changes. Renaming rather than deleting is the safer move, since the folder holds the entire fleet history.
