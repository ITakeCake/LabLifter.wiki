# Java 8 (JRE)

Catalog key: `Java8`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent EXE |
| Install method | `exe` |
| Version | 8u301 |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 150 MB |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\Raven-2.0\jre-8u301-windows-x64.exe
```

Arguments:

```
/s
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Java\jre1.8*\bin\java.exe`
* `C:\Program Files (x86)\Java\jre1.8*\bin\java.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `java.exe`.

A fallback hit only counts if its full path matches `(?i)\\jre1\.8`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**versionLabel note**

> Evidence: jre-8u301-windows-x64.exe. Note Desktop\Sci-1\10105 carries an older 8u201 - this card deliberately uses the newer staged copy.

**install note**

> Installer is ALREADY STAGED - it ships inside the Raven Lite payload. The RavenLite card's Install-RavenLite.bat wrapper already installs this JRE silently before Raven Lite, so on any machine getting Raven Lite this card is redundant. It exists because the packages sheet lists Java 8 as its own line item for SCI1 310/311/316, and a room might want it without Raven Lite.

**detect note**

> pathMustMatch pins this to Java 8 specifically. Without it the searchExe fallback would find the Java 21 that OpenJDK installs and call this satisfied.
