# Detection

Every card re detects its true state on every scan, so the GUI reports what is on the machine rather than what a past run claimed to have done.

Each card checks its known `paths` first, which is fast. If `searchExe` is set, Program Files is also searched recursively as a fallback, which is slower but catches installs in non standard locations. When `searchExe` is a generic name that other products also ship, `pathMustMatch` is a regular expression the full path of a fallback hit must satisfy.

| Method | What it checks | Cards |
|---|---|---:|
| `path` | Checks for specific files on disk. Wildcards allowed. | 39 |
| `folder` | Checks for specific folders on disk. Wildcards allowed. | 35 |
| `registry` | Reads a registry value and compares it. | 3 |
| `filematch` | Byte compares a deployed file against the source payload, so an edited or stale copy reads as broken rather than installed. | 3 |
| `appx` | Looks up a provisioned MSIX package by its Identity Name. | 0 |
| `envpath` | Reads the real machine PATH from the registry hive and checks for an entry. | 1 |

## Cards using each method

**`path`**: [AnsysHFSS](AnsysHFSS), [AppLab](AppLab), [ArduinoIDE](ArduinoIDE), [ArduinoMicroPython](ArduinoMicroPython), [CLion](CLion), [ChemistryShortcut](ChemistryShortcut), [Git](Git), [GitHubDesktop](GitHubDesktop), [Go](Go), [IntelliJIDEA](IntelliJIDEA), [JASP](JASP), [Java8](Java8), [Keil](Keil), [LTSpice](LTSpice), [LabChartAddOns](LabChartAddOns), [LabVIEW](LabVIEW), [Logisim](Logisim), [MATLAB](MATLAB), [Maven](Maven), [MbedStudio](MbedStudio), [MiniTab](MiniTab), [OpenJDK](OpenJDK), [PingPlotter](PingPlotter), [Printers](Printers), [PuTTY](PuTTY), [Python](Python), [RStudio](RStudio), [RStudioWeb](RStudioWeb), [RockwellCCW](RockwellCCW), [STLinkUpgrade](STLinkUpgrade), [SpectroFlo](SpectroFlo), [VIPM](VIPM), [VLC](VLC), [VSCode](VSCode), [Visio](Visio), [VisualStudio](VisualStudio), [WaveForms](WaveForms), [Wireshark](Wireshark), [XMALab](XMALab).

**`folder`**: [AfterMath](AfterMath), [Anaconda3](Anaconda3), [BLED112Driver](BLED112Driver), [Distance](Distance), [DotNet35](DotNet35), [EDUQOP1](EDUQOP1), [EOTN](EOTN), [FinchTV](FinchTV), [ImageJ](ImageJ), [LabChart](LabChart), [LabChartLicenseSci1](LabChartLicenseSci1), [LabChartLicenseSci2Bio](LabChartLicenseSci2Bio), [LabCourse](LabCourse), [LoggerPro](LoggerPro), [LtLabStation](LtLabStation), [MSYS2](MSYS2), [MatlabArduino](MatlabArduino), [NIELVIS](NIELVIS), [NIPackageManager](NIPackageManager), [Npcap](Npcap), [PASCOCapstone](PASCOCapstone), [QUARC](QUARC), [QuantStudio](QuantStudio), [R](R), [R423](R423), [RavenLite](RavenLite), [STLinkDriver](STLinkDriver), [SnapGeneViewer](SnapGeneViewer), [ThorlabsKinesis](ThorlabsKinesis), [TimeTagger](TimeTagger), [VSIsoShell2015](VSIsoShell2015), [VernierGraphicalAnalysis](VernierGraphicalAnalysis), [VernierGraphicalAnalysis63](VernierGraphicalAnalysis63), [VernierSpectral](VernierSpectral), [Vivado](Vivado).

**`registry`**: [ExcelAnalysisToolPak](ExcelAnalysisToolPak), [LtLabStation1106](LtLabStation1106), [VSCodeExtensions](VSCodeExtensions).

**`filematch`**: [BioFolders](BioFolders), [MatlabLabDefaults](MatlabLabDefaults), [SpectroFloConfig](SpectroFloConfig).

**`envpath`**: [PythonPath](PythonPath).
