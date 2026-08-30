# Go (Golang)

Catalog key: `Go`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | MSI Install |
| Install method | `msi` |
| Runs silently | yes |
| Detection method | `path` |
| Expected size on disk | 400 MB |
| Desktop shortcut | none, by design |

## Install

Runs msiexec against an MSI payload.

Payload, relative to the stick source root:

```
Go\go-windows-amd64.msi
```

Arguments:

```
/i "{file}" /qn /norestart ALLUSERS=1
```

## Detection

Checks for specific files on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\Go\bin\go.exe`

Fallback search: if none of the paths hit, Program Files is searched recursively for `go.exe`.

A fallback hit only counts if its full path matches `(?i)\\Go\\bin\\`.

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> Same as Git: go.exe is a compiler driver, not an application. There is no GUI to launch.

**install note**

> 0-click. Google's own MSI, machine-wide to C:\Program Files\Go, and it adds C:\Program Files\Go\bin to the SYSTEM PATH itself - so the guide's 'Confirm Go is added to PATH' needs no extra step here (unlike Maven, which ships as a bare zip and needs one). Verify on the first machine with `go version` in a NEW console; an already-open console will not see the new PATH.

**install gopath note**

> Nothing sets GOPATH and nothing should. Modern Go defaults it to %USERPROFILE%\go per user, which is exactly right on a shared laptop - each student gets their own module cache instead of fighting over one machine-wide folder.

**detect note**

> 'go.exe' is a short, generic name - pathMustMatch keeps the recursive fallback from matching some other vendor's go.exe buried in a toolchain.
