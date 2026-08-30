# OpenJDK 21 (Microsoft)

Catalog key: `OpenJDK`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 320 MB |
| Required by | [IntelliJIDEA](IntelliJIDEA), [Maven](Maven) |
| Desktop shortcut | none, by design |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Logisim Install\OpenJDK\microsoft-jdk-21.0.4-windows-x64.msi
```

Arguments:

```
/i "{file}" /qn /norestart ADDLOCAL=FeatureMain,FeatureEnvironment,FeatureJavaHome,FeatureOracleJavaSoft
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Microsoft\jdk-*\bin\java.exe`
* `C:\Program Files\Java\*\bin\java.exe`
* `C:\Program Files\Eclipse Adoptium\*\bin\java.exe`
* `C:\Program Files\OpenJDK\*\bin\java.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `java.exe`.

A fallback hit only counts if its full path matches `(?i)\\(OpenJDK|Java|Adoptium|jdk)[^\\]*\\`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install note**

> FIXED 2026-07-16: was method 'copy', which only copied the MSI + PatchMyPC helper files into Program Files WITHOUT ever installing Java. Now actually runs the Microsoft OpenJDK 21 MSI (signed: Microsoft). ADDLOCAL = JDK + PATH + JAVA_HOME + JavaSoft registry keys. WHY THIS CARD EXISTS (answered 2026-07-27, asked in the field): it was originally the Java runtime for CLASSIC Logisim 2.7.1, whose launcher found Java through those JavaSoft registry keys. Logisim was switched to Evolution 4.1.0 on 2026-07-23, and that build is a jpackage MSI that BUNDLES its own Java - so Logisim no longer needs this. NOTHING in apps.json declares requires:OpenJDK today, and Raven Lite installs its OWN Java 8 JRE inside its script rather than using this one. OpenJDK 21 therefore stays purely because it is on the ECE software list in its own right (a general-purpose JDK for coursework), NOT as a dependency of anything the tool installs. If ECE ever drops it from their list, this card can go with no other card breaking.

**detect note**

> Detects a REAL java.exe, not just a folder - the old folder check matched the junk folder the old 'copy' install created (false positive).
