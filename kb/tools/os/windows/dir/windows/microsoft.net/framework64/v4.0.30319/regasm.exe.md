---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - dotnet
aliases:
  - RegAsm.exe
  - Regasm.exe
  - Assembly Registration Tool
url:
  - https://learn.microsoft.com/dotnet/framework/tools/regasm-exe-assembly-registration-tool
  - https://learn.microsoft.com/dotnet/standard/native-interop/registering-assemblies-with-com
  - https://learn.microsoft.com/dotnet/standard/native-interop/packaging-an-assembly-for-com
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe

# description

Regasm.exe (Assembly Registration Tool) reads the metadata in a .NET Framework assembly and adds the registry entries that let COM clients create .NET Framework classes transparently. It ships with the .NET Framework (this path is the 64-bit .NET Framework 4.x copy). Related tools are Tlbexp.exe (Type Library Exporter), Tlbimp.exe and Regsvcs.exe (.NET Services Installation Tool).

## simple description

> ### 2026-11-29 Claude said
> RegAsm.exe is a Microsoft-signed .NET Framework tool that registers a .NET DLL so that older COM-based programs can use it. It writes CLSID and related keys into the registry pointing at mscoree.dll and the assembly. Developers and installers use it; normal users rarely run it. The Framework64 copy handles 64-bit registration.
>
> **SOC NOTE**: A well-known LOLBin (MITRE ATT&CK T1218.009 Regsvcs/Regasm): attackers run `regasm.exe /U payload.dll` or plain registration to execute code in a malicious assembly's `[ComUnregisterFunction]`/`[ComRegisterFunction]` methods, proxying execution through a signed binary and bypassing application control. Hunt for RegAsm launched by Office, scripts, or from user-writable paths, DLL arguments in Temp/AppData, and RegAsm making network connections.

# purpose

The tool registers the creatable classes in an assembly for use by COM. Registration creates version-dependent registry keys, allowing multiple versions of the same assembly to run side by side; Regasm.exe also creates the InProcServer32 key under `HKCR\CLSID\{...}` whose default value is Mscoree.dll. With `/tlb` it also generates and registers a type library, and with `/regfile` it writes a .reg file instead of changing the registry.

# typical use cases

| usage | description |
| --- | --- |
| `regasm myTest.dll` | Registers all public classes contained in myTest.dll. |
| `regasm myTest.dll /regfile:myTest.reg` | Generates myTest.reg with the necessary registry entries without updating the registry. |
| `regasm myTest.dll /tlb:myTest.tlb` | Registers all public classes and generates and registers the type library myTest.tlb. |
| `regasm CompanyA.UtilLib.dll` | Registers a primary interop assembly under the original type library's key. |

# options

| option | description |
| --- | --- |
| `assemblyFile` | The assembly to be registered with COM. |
| `/codebase` | Creates a Codebase registry entry with the file path for an assembly not installed in the global assembly cache; the assembly should be strong-named. |
| `/registered` | Only refers to type libraries that have already been registered. |
| `/asmpath:directory` | Specifies a directory containing assembly references. Must be used with `/regfile`. |
| `/nologo` | Suppresses the Microsoft startup banner display. |
| `/regfile [:regFile]` | Generates the specified .reg file with the needed registry entries without changing the registry. Cannot be used with `/u` or `/tlb`. |
| `/silent` or `/s` | Suppresses the display of success messages. |
| `/tlb [:typeLibFile]` | Generates a type library from the assembly containing definitions of its accessible types. |
| `/unregister` or `/u` | Unregisters the creatable classes found in assemblyFile. |
| `/verbose` | Verbose mode; lists referenced assemblies for which a type library needs to be generated, when used with `/tlb`. |
| `/?` or `/help` | Displays command syntax and options for the tool. |
