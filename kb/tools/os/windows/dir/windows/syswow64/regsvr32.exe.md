---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\regsvr32.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - lolbin
aliases:
  - regsvr32.exe
  - regsvr32
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/regsvr32
---

**fullpath**:C:\Windows\SysWOW64\regsvr32.exe

# description

regsvr32 registers .dll files as command components in the registry. It is a built-in Windows command; the SysWOW64 copy is the 32-bit version. Related tools include msiexec (`/y`, `/z`) and the .NET Regasm/Regsvcs tools.

## simple description

> ### 2026-11-29 Claude said
> regsvr32.exe registers and unregisters COM DLLs and ActiveX controls by calling functions exported by the DLL (DllRegisterServer, DllUnregisterServer, DllInstall). This SysWOW64 copy is the 32-bit version used for 32-bit DLLs on 64-bit Windows. It is a signed Microsoft binary that installers and admins use legitimately.
>
> **SOC NOTE**: Well-known LOLBin (MITRE ATT&CK T1218.010 Regsvr32): "Squiblydoo" uses `regsvr32 /s /n /u /i:http://... scrobj.dll` to run remote scriptlets (.sct) and bypass AppLocker; it is also used to load malicious DLLs. Hunt for regsvr32 with network connections, `/i:` URLs, scrobj.dll, DLLs in user-writable paths, or spawned by Office apps (Sysmon 1/3/7, Security 4688).
>

# purpose

Registers .dll files as command components in the registry, or unregisters them with `/u`. It calls DllRegisterServer, or DllInstall/DllUninstall when `/i` is used.

# typical use cases

| usage | description |
| --- | --- |
| `regsvr32 schmmgmt.dll` | Register the .dll for the Active Directory Schema snap-in. |
| `regsvr32 /u <Dllname>` | Unregister the server. |
| `regsvr32 /s <Dllname>` | Register a DLL without displaying messages. |

# options

| option | description |
| --- | --- |
| `/u` | Unregisters server. |
| `/s` | Prevents displaying messages. |
| `/n` | Prevents calling **DllRegisterServer**. Requires the `/i` parameter. |
| `/i:<cmdline>` | Passes an optional command-line string to **DllInstall**; with `/u` it calls **DllUninstall**. |
| `<Dllname>` | The name of the .dll file that will be registered. |
| `/?` | Displays help at the command prompt. |
