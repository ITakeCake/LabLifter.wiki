# IntelliJ IDEA Community Edition

Catalog key: `IntelliJIDEA`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 2800 MB |
| Requires first | [OpenJDK](OpenJDK) |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
IntelliJ\ideaIC.exe
```

Arguments:

```
/S /CONFIG="{source}\IntelliJ\silent.config" /D=C:\Program Files\JetBrains\IntelliJ IDEA Community Edition
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\JetBrains\IntelliJ IDEA Community Edition\bin\idea64.exe`
* `C:\Program Files\JetBrains\IntelliJ IDEA Community Edition*\bin\idea64.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `idea64.exe`.

A fallback hit only counts if its full path matches `(?i)\\JetBrains\\`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> 0-click. JetBrains' installers are NSIS: /S is silent, /CONFIG points at the answer file (see IntelliJ\silent.config for what each key does and why), and /D is the install directory. TWO NSIS RULES THAT LOOK LIKE BUGS AND ARE NOT: /D must be the LAST argument on the line, and its value must be UNQUOTED even though it contains spaces - NSIS reads everything after '/D=' as raw text. Do not 'fix' the missing quotes. LabDeploy launches exe cards through cmd /c with the whole command already quoted, so this survives the trip.

**install licence**

> Community Edition is genuinely free - Apache 2.0, no account, no licence server, nothing to activate. This is the one JetBrains product in the 5105 set that needs no human. Contrast the CLion card, which does.

**detect note**

> Second path is wildcarded because JetBrains appends the version to the folder name when a machine ends up with two side-by-side builds. Learned from the Python card, which hardcoded Python314 and silently missed a machine running 3.13.
