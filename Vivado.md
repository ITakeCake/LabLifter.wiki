# Xilinx Vivado

Catalog key: `Vivado`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Image Install |
| Install method | `exe` |
| Version | 2022.2 |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 40000 MB |
| Offload to local disk | yes |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
VivadoImage\bin\xsetup.bat
```

Arguments:

```
-b Install -a XilinxEULA,3rdPartyEULA -c "{source}\VivadoImage\install_config.txt"
```

Post install step: `{'path': 'C:\\Xilinx\\Vivado\\*\\data\\xicom\\cable_drivers\\nt64\\install_drivers.cmd', 'detect': ['C:\\Xilinx\\Vivado\\*\\data\\xicom\\cable_drivers\\nt64\\install_drivers_wrapper.log'], '_detect_note': "FAILSAFE for machines deployed before this hook existed. install_drivers.cmd does `set log=%dir%install_drivers_wrapper.log` and writes it in the folder it ran from, so the log's presence is direct evidence the script executed on THIS machine. Deliberately a plain file-existence check - no driver-store enumeration, no service queries, nothing that could look like reconnaissance to campus security. NOTE the 0-byte install_drivers_wrapper.log that SHIPS inside nt64\\smartlynq\\ is not this file; the pattern is pinned to the nt64 root. Verified on the bench 2026-07-27: absent on a box with Vivado but no drivers, corroborated by windrvr6/xusbdfwu services also being absent.", 'label': 'Xilinx cable drivers', '_note': "JTAG/USB cable drivers for Digilent + Xilinx programming cables. Ships INSIDE the Vivado install tree, so it cannot run until Vivado is on disk - this is the post-install mirror of Rockwell's pre-install .NET 3.5 dependency. Verified on the bench 2026-07-27: the real file is install_drivers.CMD (not .bat); install_drivers_wrapper.bat is a one-line wrapper that just calls it. Run with NO flags - the script also accepts -disable_digilent, which must NOT be used here because the ENG lab runs Digilent boards (WaveForms/Analog Discovery). Path is WILDCARDED on the version so a Vivado upgrade doesn't silently break it; newest match wins."}`

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Xilinx\Vivado`

Fallback search: if none of the paths hit, Program Files is searched recursively for `vivado.exe`.

## Shortcut

* Target: `2022.2\bin\vivado.bat`

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**shortcut note**

> Vivado MUST launch via vivado.bat (it sets the library paths). A shortcut straight to vivado.exe throws 'librdi_commonmain.dll was not found' - the exact error from the ECE field-test doc.

**versionLabel note**

> Evidence: shortcutTarget and install_config both reference 2022.2
