# PASCO Capstone

Catalog key: `PASCOCapstone`. Defined in [`gui/config/apps.json`](https://github.com/ITakeCake/LabLifter/blob/main/gui/config/apps.json).

## At a glance

| Property | Value |
|---|---|
| Install type | Silent Install |
| Install method | `exe` |
| Runs silently | yes |
| Detection method | `folder` |
| Expected size on disk | 700 MB |

## Install

Runs a vendor EXE installer with silent switches.

Payload, relative to the stick source root:

```
Science\PASCO-Capstone\PASCO_Capstone-2.5.2.3-x64.exe
```

Arguments:

```
/s /v"/qn LICENCEKEY=19f5d-hr0o4-4c1r0-sumc1-n0rkq-oce1o DISABLE_SOFTWARE_UPDATES=1"
```

## Detection

Checks for specific folders on disk. Wildcards allowed.

Checked paths:

* `C:\Program Files\PASCO scientific\PASCO Capstone`
* `C:\Program Files (x86)\PASCO scientific\PASCO Capstone`

Fallback search: if none of the paths hit, Program Files is searched recursively for `PASCO Capstone.exe`.

## Notes from the catalog

Quoted from `apps.json`. These record why the card is built the way it is.

**install unblocked**

> UNBLOCKED 2026-08-06. This was the ONLY card in the catalog with no payload file, and it alone blocked SCI2-249A (otherwise 13/13). Both missing pieces turned up in the school's own postdeploy share:
>   INSTALLER: stuffywuffy\10107\Fall '25\Capstone\PASCO_Capstone-2.5.2.3-x64.exe (310.7 MB), byte-identical duplicate in 10107\New\Capstone\. Staged here and hash-verified against the source.
>   SITE LICENCE KEY: stuffywuffy\10107\Fall '25\Capstone\Capstone License.docx = 19f5d-hr0o4-4c1r0-sumc1-n0rkq-oce1o
> The previous note here said PASCO's silent install 'requires a site LICENSEKEY nobody has produced yet'. It has now been produced.

**install arguments are VENDOR DOCUMENTED**

> NOT INFERRED - PASCO's own published syntax, unlike the guessed switches on QuantStudio/Kinesis/VIPM. Source: PASCO Knowledge Base article 22, 'Install PASCO Capstone license key with a command line switch (Windows)':
>     PASCO_Capstone-x.y.z.w.exe /s /v"/qn LICENCEKEY=<My_Key> DISABLE_SOFTWARE_UPDATES=1"
> THE SPELLING IS A TRAP: the property is LICENCEKEY - British spelling, with a C. LICENSEKEY with an S is silently ignored, and you get an unlicensed TRIAL install that still detects GREEN. If Capstone opens as a trial on the pilot, check this first.
> DISABLE_SOFTWARE_UPDATES=1 is also vendor-documented and included deliberately: lab machines should not prompt students to update.
> Vendor caveats: requires Capstone 1.13+ (2.5.2.3 qualifies); a valid site licence is required for command-line install; PASCO explicitly does not support third-party deployment tools. Also documented - version 2.6.0 has a silent-install bug that reverts to trial, so if we ever move to 2.6.x go straight to 2.6.1 or later.

**install engine note**

> The binary carries ISSetup.dll, which normally means an InstallShield INSTALLSCRIPT project where /s replays a recorded setup.iss rather than meaning 'quiet' - the trap that bit SpectroFlo and QuantStudio. PASCO is the exception: it also carries MSI markers, PASCO documents the Basic-MSI /s /v"/qn ..." form directly, and they publish a separate KB on extracting the inner MSI. Trust the vendor doc over the ISSetup.dll heuristic here. But if the pilot puts a dialog on screen, that heuristic is why - and the documented fallback is to extract the MSI and call msiexec /i Capstone.msi /qn LICENCEKEY=... directly.

**install version open**

> The packages sheet asks for 2.12.2 and notes 'IST prefers most recent version installed where possible'. 2.5.2.3 is what is on the school's own postdeploy share, i.e. what last year's 249A laptops actually ran. Getting 2.12.2 is a public download from pasco.com/downloads/capstone - no network share needed. The silent syntax is version-independent (1.13+), so a bump is a payload swap plus a versionLabel edit and nothing else.

**install rooms**

> SCI2-249A only. SCI2 241 also lists Capstone but is a 15-laptop MAC cart, out of scope for LabDeploy entirely. For whoever owns the Macs, PASCO documents: open -a '/Applications/PASCO Capstone.app' --args /Install <key>

**install detect unverified**

> Detect paths are the VENDOR DEFAULT, not observed on a real machine. Confirm on the 249A pilot. If the folder is named differently, detection fails closed (reads red), which is the safe direction.
