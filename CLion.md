# CLion

Catalog key: `CLion`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 2600 MB |
| Requires first | [VisualStudio](VisualStudio) |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
CLion\CLion.exe
```

Arguments:

```
/S /CONFIG="{source}\CLion\silent.config" /D=C:\Program Files\JetBrains\CLion
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\JetBrains\CLion\bin\clion64.exe`
* `C:\Program Files\JetBrains\CLion*\bin\clion64.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `clion64.exe`.

A fallback hit only counts if its full path matches `(?i)\\JetBrains\\`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> Same NSIS mechanics as IntelliJ - see that card for the /D quoting rule.

**install licence warning**

> CLION IS NOT FREE THE WAY INTELLIJ COMMUNITY IS, and this is the single biggest gotcha in the 5105 set. There is no Community Edition. JetBrains offers a free non-commercial tier, but it activates PER USER against a JetBrains account with telemetry consent - it cannot be baked into the image, and every student would be prompted on first launch. The alternatives are a UNIV classroom/educational licence (JetBrains grants these free to universities; it produces an activation code or a licence-server URL that CAN be pre-seeded) or a paid seat. UNRESOLVED - someone has to ask JetBrains or check whether UNIV already holds a classroom licence. The install itself is silent either way; only activation is open.

**install requires note**

> requires:VisualStudio is what the guide means by 'MSVC Toolset, Windows SDK, Git, and CMake detected'. CLion bundles its own CMake and ninja, so it needs neither from Visual Studio - what it needs is the MSVC compiler and the Windows SDK. CHECK THIS ON THE FIRST MACHINE: LabDeploy-InstallerSources\VS_Layout is a 1.9 GB offline layout whose Response.json asks for Microsoft.VisualStudio.Workload.NativeDesktop, but the layout folder contains no Microsoft.VisualCpp.Tools.HostX64 and no Windows SDK packages. Either the installer downloads them at install time (fine on a working network, fatal if campus HTTPS interception bites the way it bit winget) or the C++ toolchain never lands and CLion has nothing to compile with. The one-line test after imaging machine 1 is to open a Developer Command Prompt and run `cl` - the guide's own verification step.
