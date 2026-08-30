# Python on system PATH

Catalog key: `PythonPath`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `envpath` |
| Expected size on disk | 1 MB |
| Requires first | [Python](Python) |
| Desktop shortcut | none, by design |
| Counts toward fleet health | no |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Python\Set-PythonPath.bat
```

## Detection

Reads the real machine PATH from the registry hive and checks for an entry.

Executable: `python.exe`

Scope: `machine`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> There is no application here - the deliverable is that `python` and `pip` resolve in a fresh console for every user.

**excludeFromFleetHealth note**

> Same reasoning as MatlabLabDefaults. The 60 ENG machines already deployed have never had this checked, so switching it on fleet-wide would turn every one of them YELLOW on the dashboard overnight - burying the machines that genuinely need attention behind a mass alarm we cannot yet justify. The card still shows red in the GUI and is still installable per machine, it just does not colour the fleet map. REMOVE THIS FLAG once the fleet has been swept and yellow would mean something real.

**install note**

> Puts the machine-wide Python folder and its Scripts folder at the FRONT of the system PATH, writing the registry directly (setx truncates PATH at 1024 chars, which on a loaded lab image would amputate the tools installed before it; SetEnvironmentVariable flattens REG_EXPAND_SZ to REG_SZ). Idempotent - re-running is a no-op. Set-PythonPath.ps1 carries the full explanation.

**install requires note**

> requires:Python is what makes this card unusable before Python exists, which is exactly the intent. It is not decorative: the engine's dependency chain checks it at install time and, if Python is missing, installs Python FIRST and then comes back to this card automatically. If Python still cannot be installed it stops with E67 "needs Python 3.14 installed first" instead of running a PATH fix for an interpreter that is not there.

**install no alias deletion**

> This deliberately does NOT delete or disable the App Execution Alias stubs. They are OS components, they are recreated per-user at profile creation, and the supported way to turn them off is a per-user Settings toggle that cannot be baked into an image. Windows searches SYSTEM path entries before USER ones, so a correct system PATH makes the stubs harmless - the smaller and more durable intervention. Proven on the bench: with Python313 on the system path, `where.exe python` lists the real 105816-byte interpreter ahead of the 0-byte stub.

**detect note**

> Ground truth, re-read on every scan: resolve python.exe against the MACHINE path and require a real, non-zero-byte file. Two deliberate choices. SCOPE=MACHINE because only the system path is true for every student - a hit on the imaging tech's user path would certify a machine nobody else can use (the per-user trap the Excel ToolPak card documents), and it is also what keeps the 0-byte WindowsApps alias stub out of the answer, since that folder lives on the USER path. NO pathMustMatch on purpose: with scope=machine the only way python.exe is on the system path is a real machine-wide install, so pinning the folder name would only create false reds for a lab that installed Python somewhere non-standard.
