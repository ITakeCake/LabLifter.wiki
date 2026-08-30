# Apache Maven

Catalog key: `Maven`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | File Copy + PATH |
| Install method | `copy` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 12 MB |
| Requires first | [OpenJDK](OpenJDK) |
| Desktop shortcut | none, by design |

## Install

Deploys files to a destination folder. Used for portable apps and config payloads.

Payload, relative to the stick source root:

```
Maven\apache-maven
```

Deployed to: `C:\Program Files\Apache\Maven`

Post install step: `{'path': 'C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe', 'arguments': '-NoProfile -ExecutionPolicy Bypass -File "{source}\\Maven\\Set-MavenEnv.ps1"', 'label': 'MAVEN_HOME + system PATH', 'detect': ['C:\\Program Files\\Apache\\Maven\\.labdeploy-env'], '_path_note': "The FULL path to powershell.exe, not the bare name. Invoke-AppPostInstall resolves install.postInstall.path with Resolve-Path, which searches the filesystem and NOT the PATH environment variable - a bare 'powershell.exe' resolves only by luck of the working directory."}`

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Apache\Maven\bin\mvn.cmd`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> mvn is a command-line build tool. IntelliJ drives it directly.

**install note**

> Apache publishes Maven as a plain binary .zip with no installer, so this is a two-part card: copy the tree, then set the two environment variables the guide asks for (MAVEN_HOME and %MAVEN_HOME%\bin on the system PATH). The copy method takes the CONTENTS of sourceSub, so Maven\apache-maven\bin\... lands as C:\Program Files\Apache\Maven\bin\... exactly as the guide specifies. Set-MavenEnv.ps1 does the environment half and carries its own long explanation of why it writes the registry directly instead of using setx (setx truncates PATH at 1024 characters, which on a loaded lab image would amputate the tools installed before it).

**install requires note**

> requires:OpenJDK is real, not decorative - mvn.cmd refuses to start without JAVA_HOME, which the OpenJDK 21 MSI sets via ADDLOCAL=...,FeatureJavaHome. If Maven ever lands before the JDK, the post-install script logs a loud warning instead of silently producing a Maven that cannot run.

**detect note**

> Deliberately NO searchExe. mvn.cmd is a batch file, not an exe, so the recursive exe search cannot find it anyway - and IntelliJ bundles its own Maven under the IDE's plugins folder, which a loose search would match and report as a green Maven card while `mvn -version` still fails in a terminal.
