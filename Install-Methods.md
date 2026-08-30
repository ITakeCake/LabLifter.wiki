# Install methods

Every card declares one `install.method`. The card face shows a friendly label, which `install.methodLabel` can override for special cases such as large vendor images.

## Methods in the engine

| Method | What it does | Cards using it |
|---|---|---:|
| `exe` | Runs a vendor EXE installer with silent switches. | 56 |
| `msi` | Runs msiexec against an MSI payload. | 13 |
| `msix` | Provisions an MSIX package machine wide with Add-AppxProvisionedPackage. | 0 |
| `copy` | Deploys files to a destination folder. Used for portable apps and config payloads. | 11 |
| `winget` | Installs from the winget catalog. Needs internet at install time. | 1 |
| `psadt` | Runs a PowerShell App Deployment Toolkit package. | 0 |

ZIP payloads have no runtime method. They are pre extracted into sources, then deployed with `copy` for portable apps, or `exe` when the archive contains an installer.

## Card labels in use

| Label shown on the card | Cards |
|---|---:|
| Silent EXE | 24 |
| MSI Install | 11 |
| File Copy | 8 |
| Scripted Config | 6 |
| Scripted Install | 6 |
| Image Install | 3 |
| Config Copy | 2 |
| Desktop Shortcut | 2 |
| Silent Install | 2 |
| Attended Install | 1 |
| Driver Install | 1 |
| Driver Install (pnputil) | 1 |
| File Copy + PATH | 1 |
| GUI Image Install | 1 |
| Interactive (NI wizard) | 1 |
| Interactive (bundled Npcap wizard) | 1 |
| Interactive (licence key) | 1 |
| Interactive (licence) | 1 |
| Licensed Install | 1 |
| Offline NIPM Install | 1 |
| Silent (bootstrapper) | 1 |
| Silent (mpm) | 1 |
| Silent (unverified) | 1 |
| Silent DVD (verify 1st run) | 1 |
| Windows Feature (DISM) | 1 |
| winget | 1 |

## Options a card can set

| Field | Meaning |
|---|---|
| `sourceSub` | Path to the payload, relative to the stick source root. |
| `arguments` | Command line passed to the installer. The tokens for file and source are substituted at run time. |
| `destination` | Target folder for `copy` deployments. |
| `expectedSizeMB` | Drives the estimated progress bar. Percent comes from disk space consumed against this value, capped at 95 percent. |
| `requires` | Prerequisite cards, installed first. The chain guard is keyed per application and per dependency. |
| `installLast` | Puts the card in the heavy or licence sensitive group, rank 10. |
| `installOrder` | Explicit rank that overrides everything else. Lower runs earlier. |
| `offload` | Copies the payload folder to local disk, installs from there, then deletes it. Falls back to installing from the stick when free space is short. |
| `postInstall` | Extra step run after the installer returns. |
| `autoFollow` | Another card that is queued immediately after this one. |
| `fallback` | Alternate payload if the primary one fails. |
| `excludeFromInstallAll` | Card is skipped by Install All and must be run deliberately. |
| `methodLabel` | Overrides the label shown on the card face. |

## Batch order

Install All sorts with one stable rank sort:

* Rank 0: normal cards.
* Rank 10: cards with `installLast`, meaning heavy or licence sensitive.
* Rank 20: cards whose label marks them interactive, meaning a human is needed.
* `installOrder` overrides all three. Lower runs earlier.

Ties keep the on screen order from `rooms.json`, so the batch runs top to bottom as displayed. Every run logs the resolved order.

Cards that offload to local disk: [AnsysHFSS](AnsysHFSS), [LabVIEW](LabVIEW), [MATLAB](MATLAB), [RockwellCCW](RockwellCCW), [Vivado](Vivado).
