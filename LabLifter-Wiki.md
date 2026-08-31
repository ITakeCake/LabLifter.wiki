LabLifter is a smart checklist on a USB stick for the heavyweight installers that Intune and SCCM cannot carry. This wiki documents the application catalog: what is supported, how each card installs, how it proves it is really installed, and what a human still has to do.

Everything here is generated from [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json), the same file the deployment engine runs from, so it cannot drift from what the tool actually does.

## Start here

* [Setting up a master](Setting-up-a-master), how to turn a PC into the fleet master and cut sticks from it.
* [Supported Applications](Supported-Applications), all 81 cards in one table.
* [Install Methods](Install-Methods), the install methods and every option a card can set.
* [Detection](Detection), how a card proves the application is really on the machine.
* [Dependencies and Install Order](Dependencies-and-Install-Order), prerequisite chains and pinned positions.
* [Human Steps](Human-Steps), the cards that still need a person.

## Catalog at a glance

| Measure | Count |
|---|---:|
| Application cards | 81 |
| Silent end to end | 76 |
| Attended on purpose | 5 |
| Cards with a prerequisite | 15 |
| First launch tracked | 12 |
| Offloaded to local disk for install | 5 |
| Installed from winget | 1 |
| Installed from a staged offline payload | 80 |

## How to read a card page

Each application page opens with an at a glance table: install type, install method, version, whether it runs silently, how it is detected, expected size on disk, prerequisites, and whether a first launch is tracked. Below that are the payload path and arguments, the exact detection paths, any shortcut behaviour, any uninstall override, and the engineering notes quoted from the catalog explaining why the card is built the way it is.

As an example, [MATLAB](MATLAB) is an image based install that runs from a staged MathWorks image, is pinned second to last in the batch, and is followed immediately by [MatlabArduino](MatlabArduino), which adds the Arduino support packages silently.
