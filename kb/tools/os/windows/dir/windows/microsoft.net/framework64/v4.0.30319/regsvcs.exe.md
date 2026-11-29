---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegSvcs.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - dotnet
  - com-plus
  - lolbin
aliases:
  - RegSvcs.exe
  - .NET Services Installation Tool
url:
  - https://learn.microsoft.com/dotnet/framework/tools/regsvcs-exe-net-services-installation-tool
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegSvcs.exe

# description

`RegSvcs.exe` is the .NET Services Installation tool from the .NET Framework. It loads and registers an assembly, generates, registers and installs a type library into a COM+ application, and configures services added programmatically to classes. Related tools: Regasm.exe, Installutil.exe.

## simple description

> ### 2026-11-29 Claude said
> RegSvcs.exe is a .NET Framework tool used to register .NET components as COM+ (Enterprise Services) applications. Administrators or installers point it at a strong-named DLL and it creates or updates the COM+ application and its type library. It is Microsoft-signed and present on most Windows systems. Normal use is rare outside software installation.
>
> **SOC NOTE**: Known proxy-execution LOLBin (MITRE ATT&CK T1218.009 Regsvcs/Regasm): loading an attacker DLL runs code in register/unregister functions (ComRegisterFunction/ComUnregisterFunction) under a signed binary, bypassing application control. Hunt for RegSvcs.exe launched by scripts or Office, loading DLLs from user-writable paths, or making network connections.
>

# purpose

Registers .NET assemblies with COM+. Requires a strong-named source assembly and administrative privileges. If no application name is given, it can be generated from the assembly; if no type library name is given, the assembly name is used.

# typical use cases

| usage | description |
| --- | --- |
| `regsvcs /appname:myTargetApp myTest.dll` | Add all public classes in myTest.dll to the existing COM+ application myTargetApp and produce myTest.tlb. |
| `regsvcs /appname:myTargetApp /tlb:newTest.tlb myTest.dll` | Same, producing the newTest.tlb type library. |
| `regsvcs /u myTest.dll` | Uninstall the target application. |

# options

| option | description |
| --- | --- |
| `assemblyFile.dll` | The source assembly file; must be signed with a strong name. |
| `/appdir:path` | Specifies the root directory of the application. |
| `/appname:applicationName` | Specifies the name of the COM+ application to either find or create. |
| `/c` | Creates the target application. |
| `/componly` | Configures components only; ignores methods and interfaces. |
| `/exapp` | Specifies to the tool to expect an existing application. |
| `/extlb` | Uses an existing type library. |
| `/fc` | Finds or creates the target application. |
| `/help` | Displays command syntax and options for the tool. |
| `/noreconfig` | Does not reconfigure an existing target application. |
| `/nologo` | Suppresses the Microsoft startup banner display. |
| `/parname:name` | Specifies the name or id of the COM+ application to either find or create. |
| `/reconfig` | Reconfigures an existing target application (default). |
| `/tlb:typelibraryfile` | Specifies the type library file to install. |
| `/u` | Uninstalls the target application. |
| `/quiet` | Quiet mode; suppresses the logo and success message display. |
| `/?` | Displays command syntax and options for the tool. |
