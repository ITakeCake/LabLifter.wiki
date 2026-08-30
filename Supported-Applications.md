# Supported applications

81 application cards, generated from [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json), the same file the deployment engine runs from.

Click any application for its payload, arguments, detection paths, dependencies, and the human steps it still needs.

| Application | Version | Install type | Detection | Requires | First launch tracked |
|---|---|---|---|---|:---:|
| [.NET Framework 3.5 (Windows Feature)](DotNet35) | . | Windows Feature (DISM) | `folder` | . | . |
| [ADInstruments LabChart](LabChart) | 8.1.31 | Interactive (licence key) | `folder` | . | yes |
| [Anaconda3 (Python distribution)](Anaconda3) | 2026.07-1 | Silent EXE | `folder` | . | . |
| [Ansys Electronics Desktop](AnsysHFSS) | 2025 R2 | Image Install | `path` | . | . |
| [Apache Maven](Maven) | . | File Copy + PATH | `path` | [OpenJDK](OpenJDK) | . |
| [Arduino App Lab](AppLab) | . | Silent EXE | `path` | . | . |
| [Arduino IDE](ArduinoIDE) | . | File Copy | `path` | . | yes |
| [Arduino Lab for MicroPython](ArduinoMicroPython) | . | File Copy | `path` | . | . |
| [Biology Public Desktop Folders](BioFolders) | . | Config Copy | `filematch` | . | . |
| [BLED112 USB Driver (Silicon Labs)](BLED112Driver) | 1.2.0 (2013 signed pkg) | Driver Install (pnputil) | `folder` | . | . |
| [Chemistry Shortcut (Public Desktop)](ChemistryShortcut) | . | Scripted Config | `path` | . | . |
| [CLion](CLion) | . | Silent EXE | `path` | [VisualStudio](VisualStudio) | . |
| [Cytek SpectroFlo](SpectroFlo) | 3.0.3 | Attended Install | `path` | . | yes |
| [Digilent WaveForms](WaveForms) | . | Silent EXE | `path` | . | . |
| [Distance 7.5](Distance) | 7.5 | Silent EXE | `folder` | . | . |
| [EOTN (SimCC / SimVC)](EOTN) | . | Silent EXE | `folder` | . | . |
| [Excel Data Analysis Add-Ons](ExcelAnalysisToolPak) | . | Scripted Config | `registry` | . | . |
| [FinchTV](FinchTV) | . | MSI Install | `folder` | . | . |
| [Git for Windows](Git) | . | Silent EXE | `path` | . | . |
| [GitHub Desktop](GitHubDesktop) | . | MSI Install | `path` | [Git](Git) | . |
| [Go (Golang)](Go) | . | MSI Install | `path` | . | . |
| [ImageJ](ImageJ) | . | File Copy | `folder` | . | . |
| [IntelliJ IDEA Community Edition](IntelliJIDEA) | . | Silent EXE | `path` | [OpenJDK](OpenJDK) | . |
| [JASP](JASP) | . | MSI Install | `path` | . | . |
| [Java 8 (JRE)](Java8) | 8u301 | Silent EXE | `path` | . | . |
| [Keil MDK (uVision 5)](Keil) | 5.41 | Silent Install | `path` | . | . |
| [LabChart Add-Ons (Biology)](LabChartAddOns) | . | Scripted Install | `path` | [LabChart](LabChart) | . |
| [LabChart Licence - SCI1 (111/209/310/311/316)](LabChartLicenseSci1) | . | File Copy | `folder` | [LabChart](LabChart) | . |
| [LabChart Licence - SCI2 Biology (142/143/145)](LabChartLicenseSci2Bio) | . | File Copy | `folder` | [LabChart](LabChart) | . |
| [Logisim Evolution](Logisim) | . | MSI Install | `path` | . | yes |
| [Lt LabStation](LtLabStation) | 1.0.4 | Interactive (licence) | `folder` | . | . |
| [Lt LabStation 1.10.6](LtLabStation1106) | 1.10.6 | MSI Install | `registry` | . | . |
| [Lt LabStation Course Content](LabCourse) | . | File Copy | `folder` | . | yes |
| [LTSpice](LTSpice) | . | MSI Install | `path` | . | yes |
| [MATLAB](MATLAB) | R2026a | GUI Image Install | `path` | . | yes |
| [MATLAB + Simulink Arduino Support](MatlabArduino) | . | Silent (mpm) | `folder` | [MATLAB](MATLAB) | . |
| [MATLAB Lab Defaults (UNIV)](MatlabLabDefaults) | . | Config Copy | `filematch` | [MATLAB](MATLAB) | . |
| [Mbed Studio](MbedStudio) | . | Silent EXE | `path` | . | . |
| [Microsoft Visio (Microsoft 365)](Visio) | . | Licensed Install | `path` | . | . |
| [MiniTab (web app shortcut)](MiniTab) | . | Desktop Shortcut | `path` | . | . |
| [MS Visual Studio 2015 Shell (Isolated)](VSIsoShell2015) | . | Silent (bootstrapper) | `folder` | . | . |
| [MSYS2](MSYS2) | . | Silent EXE | `folder` | . | . |
| [NI ELVIS](NIELVIS) | . | Interactive (NI wizard) | `folder` | . | . |
| [NI LabVIEW 2021 SP1 (32-bit) + ELVIS III](LabVIEW) | 2021 SP1 | Offline NIPM Install | `path` | . | . |
| [NI Package Manager](NIPackageManager) | . | Silent EXE | `folder` | . | . |
| [Npcap (packet capture driver)](Npcap) | . | Silent EXE | `folder` | . | . |
| [OpenJDK 21 (Microsoft)](OpenJDK) | . | MSI Install | `path` | . | . |
| [PASCO Capstone](PASCOCapstone) | . | Silent Install | `folder` | . | . |
| [Pine AfterMath](AfterMath) | 1.6.10523 | File Copy | `folder` | . | . |
| [PingPlotter](PingPlotter) | . | Silent EXE | `path` | . | . |
| [PuTTY](PuTTY) | . | MSI Install | `path` | . | . |
| [Python 3.14](Python) | 3.14.6 | Silent EXE | `path` | . | . |
| [Python on system PATH](PythonPath) | . | Scripted Config | `envpath` | [Python](Python) | . |
| [Quanser QUARC 2025](QUARC) | . | Scripted Install | `folder` | . | . |
| [QuantStudio Design & Analysis](QuantStudio) | . | Silent (unverified) | `folder` | . | yes |
| [R for Windows](R) | 4.3.2 | Silent EXE | `folder` | . | . |
| [R for Windows 4.2.3](R423) | 4.2.3 | Silent EXE | `folder` | . | . |
| [Raven Lite 2](RavenLite) | 2.0.5 | Scripted Install | `folder` | . | yes |
| [Rockwell CCW](RockwellCCW) | . | Silent DVD (verify 1st run) | `path` | [DotNet35](DotNet35), [VSIsoShell2015](VSIsoShell2015) | . |
| [RStudio](RStudio) | 2026.07.1+147 | Silent EXE | `path` | [R](R) | yes |
| [RStudio Web](RStudioWeb) | . | Desktop Shortcut | `path` | . | . |
| [SCI Laptop Printers](Printers) | . | Scripted Config | `path` | . | yes |
| [SnapGene Viewer](SnapGeneViewer) | . | Silent EXE | `folder` | . | . |
| [SpectroFlo Instrument Config (bio cart)](SpectroFloConfig) | . | Scripted Config | `filematch` | [SpectroFlo](SpectroFlo) | . |
| [ST-LINK Driver](STLinkDriver) | . | Driver Install | `folder` | . | . |
| [ST-Link Firmware Upgrader](STLinkUpgrade) | . | File Copy | `path` | . | . |
| [Swabian Time Tagger](TimeTagger) | 2.22.2 | MSI Install | `folder` | . | . |
| [Thorlabs EDU-QOP1 (Quantum Optics Kit)](EDUQOP1) | 1.2.1.3 | Silent EXE | `folder` | . | . |
| [Thorlabs Kinesis](ThorlabsKinesis) | 1.14.60 (32-bit wow64) | Silent EXE | `folder` | . | . |
| [Vernier Graphical Analysis](VernierGraphicalAnalysis) | 5.11.0-2168 | Silent EXE | `folder` | . | . |
| [Vernier Graphical Analysis 6.3](VernierGraphicalAnalysis63) | 6.3.0-4396 | Scripted Install | `folder` | . | . |
| [Vernier Logger Pro](LoggerPro) | 3.11 + 3.15/3.16.2 per room | Scripted Install | `folder` | . | yes |
| [Vernier Spectral Analysis](VernierSpectral) | 5.1.0-2993 | Scripted Install | `folder` | . | . |
| [VI Package Manager](VIPM) | 22.0.2371 (VIPM 2022) | Silent EXE | `path` | [LabVIEW](LabVIEW) | . |
| [Visual Studio 2022](VisualStudio) | . | Image Install | `path` | . | . |
| [Visual Studio Code](VSCode) | . | Silent EXE | `path` | . | . |
| [VLC](VLC) | 3.0.23 | winget | `path` | . | . |
| [VS Code Extensions (CSE set)](VSCodeExtensions) | . | Scripted Config | `registry` | [VSCode](VSCode) | . |
| [Wireshark](Wireshark) | . | Interactive (bundled Npcap wizard) | `path` | . | . |
| [Xilinx Vivado](Vivado) | 2022.2 | Image Install | `folder` | . | . |
| [XMALab](XMALab) | . | MSI Install | `path` | . | . |
