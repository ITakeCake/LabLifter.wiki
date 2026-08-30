# VS Code Extensions (CSE set)

Catalog key: `VSCodeExtensions`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Scripted Config |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `registry` |
| Expected size on disk | 300 MB |
| Requires first | [VSCode](VSCode) |
| Install order override | 94 |
| Desktop shortcut | none, by design |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
VSCode\Extensions\Install-VSCodeExtensions.bat
```

## Detection

Reads a registry value and compares it.

Registry key: `HKLM:\SOFTWARE\LabDeploy\VSCodeExtensions`

Registry value: `Configured`

## Shortcut

* No desktop shortcut is created for this card.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**noShortcut note**

> There is no application here - the result is six extensions already present the first time any student opens VS Code.

**install note**

> The guide lists six `code --install-extension` lines and then admits the problem it creates: 'VS Code extensions are user-scoped by default. For shared lab devices, deploy through Intune/GPO/login script if every user must receive them automatically.' No login script exists for these carts. Running those commands while imaging would configure the imaging TECH's VS Code and nobody else's - the identical per-user trap the Excel Analysis ToolPak card documents. This card answers it the same way: it drives the real VS Code CLI with --extensions-dir pointed at C:\Users\Default\.vscode\extensions, the template Windows copies into every new profile, so every student gets the set on first launch.

**install extensions**

> ms-python.python, ms-python.vscode-pylance, ms-vscode.cpptools, vscjava.vscode-java-pack, golang.go, eamodio.gitlens - the guide's list verbatim.

**install offline**

> Installs from .vsix files staged in VSCode\Extensions\, never from the marketplace. Two reasons: campus HTTPS interception has already broken one network-dependent installer on this fleet (see the PuTTY card's winget note), and pinning the .vsix files means a laptop imaged in September gets the same extension versions as one imaged in August.

**install installOrder**

> 94 puts it after VS Code itself and after the bulk of the batch, next to the other scripted-config cards (Chemistry shortcut and Excel ToolPak at 95). It is fast; it just must not race the VS Code install.

**detect note**

> A MACHINE-WIDE marker the script writes LAST, and only after re-reading the Default profile through `code --list-extensions` and confirming every staged extension is there. So a green card means verified, not attempted. Same reasoning as the Excel Analysis ToolPak card: the thing that actually matters lives in C:\Users\Default, an unloaded profile template that detection cannot inspect directly, so a verified marker is the only honest machine-scoped evidence.
