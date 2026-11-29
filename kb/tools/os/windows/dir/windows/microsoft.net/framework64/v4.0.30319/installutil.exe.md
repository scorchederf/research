---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\InstallUtil.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - dotnet
  - lolbin
aliases:
  - InstallUtil.exe
  - Installer tool
  - Installutil.exe (Installer tool)
url:
  - https://learn.microsoft.com/dotnet/framework/tools/installutil-exe-installer-tool
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\InstallUtil.exe

# description

The .NET Framework Installer tool, a command-line utility that installs and uninstalls server resources by executing the installer components in specified assemblies, working with the System.Configuration.Install namespace. This is the 64-bit copy shipped with the 64-bit .NET Framework 4.x CLR; the 64-bit CLR ships both 32-bit and 64-bit versions. It is also installed with Visual Studio.

## simple description

> ### 2026-11-29 Claude said
> InstallUtil.exe is a Microsoft-signed .NET tool that developers use to install things like Windows services written in C# or VB.NET. You point it at a .NET assembly and it runs the "installer" classes inside that assembly. It writes .InstallLog and .InstallState files next to the assembly. On normal workstations it is rarely used outside of software deployment.
>
> **SOC NOTE**: Classic LOLBin for defense evasion and AppLocker bypass: MITRE ATT&CK T1218.004 (System Binary Proxy Execution: InstallUtil). Attackers run `InstallUtil.exe /logfile= /LogToConsole=false /U payload.dll` so the malicious code sits in the Uninstall method and executes under a signed Microsoft binary. Hunt for InstallUtil launched by Office, scripts, or from user-writable paths, with `/U` and empty `/LogFile=`, and for unexpected child processes or network connections. Leftover *.InstallLog / *.InstallState files are forensic artifacts.
>

# purpose

Installutil.exe uses reflection to inspect the specified assemblies and find all Installer types with RunInstallerAttribute set to true, then executes Installer.Install or Installer.Uninstall on each. Installation is transactional (if one assembly fails, all are rolled back); uninstall is not. Without options it writes InstallUtil.InstallLog, assemblyname.InstallLog and assemblyname.InstallState into the assembly's directory. It cannot install delay-signed assemblies or C++ native services. All options and parameters are written to the log file (passwords via /Password are masked), so `/LogFile=` with no file name suppresses the log.

# typical use cases

| usage | description |
| --- | --- |
| `installutil /?` | Display command syntax and options. |
| `installutil /? myAssembly.exe` | Also display options supported by installer components in the assembly. |
| `installutil myAssembly.exe` | Execute the installer components in the assembly. |
| `installutil /AssemblyName "myAssembly, Culture=neutral, PublicKeyToken=0038abc9deabfle5, Version=4.0.0.0"` | Execute installers in a GAC assembly specified by strong name. |
| `installutil /u myAssembly.exe` | Execute the uninstaller components in the assembly. |
| `installutil /u myAssembly1.exe myAssembly2.exe` | Uninstall several assemblies; position of `/u` does not matter. |
| `installutil /LogFile=myLog.InstallLog myAssembly.exe` | Write progress information to a named log file. |
| `installutil /LogFile= /email=admin@mycompany.com myAssembly.exe` | Pass a custom installer option and suppress the log file. |

# options

| option | description |
| --- | --- |
| `assembly` | File name of the assembly whose installer components to execute; omit when using `/AssemblyName`. |
| `/h[elp]` or `/?` | Displays command syntax and options for the tool. |
| `/help` *assembly* or `/?` *assembly* | Also displays additional options recognized by installers in the assembly (from Installer.HelpText). |
| `/AssemblyName "assemblyName,Version=...,Culture=...,PublicKeyToken=..."` | Strong name of an assembly registered in the GAC; must be fully qualified and quoted. |
| `/InstallStateDir=[directoryName]` | Directory of the .InstallState file used to uninstall; default is the assembly's directory. |
| `/LogFile=[filename]` | Log file for installation progress; default assemblyname.InstallLog; empty value disables logging. |
| `/LogToConsole={true\|false}` | `true` shows output on the console; `false` (default) suppresses it. |
| `/ShowCallStack` | Writes the call stack to the log file if an exception occurs. |
| `/u[ninstall]` | Uninstalls the specified assemblies; applies to all assemblies regardless of position. |
