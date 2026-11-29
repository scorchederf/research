---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - dotnet
  - compiler
  - lolbin
aliases:
  - csc.exe
  - C# compiler
url:
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/output
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/inputs
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/code-generation
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/errors-warnings
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/language
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/security
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/advanced
  - https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/miscellaneous
  - https://learn.microsoft.com/visualstudio/msbuild/csc-task?view=visualstudio
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe

# description

`csc.exe` is the C# compiler. It is usually located in the `Microsoft.NET\Framework\<Version>` folder under the Windows directory, and multiple copies exist when several .NET Framework versions are installed. .NET Framework projects use `csc.exe` (wrapped by the MSBuild `Csc` task) to produce executables, DLLs or `.netmodule` files; every option is available as `-option` and `/option`.

## simple description

> ### 2026-11-29 Claude said
> csc.exe is the C# compiler that ships with the .NET Framework on every Windows machine. It turns C# source code (.cs files) into .exe or .dll programs. Developers normally run it indirectly through Visual Studio or MSBuild, so an end user or a server process calling it directly is unusual. Because it is Microsoft-signed and always present, attackers can use it to build malware on the victim machine instead of dropping a ready-made binary.
>
> **SOC NOTE**: Compile-after-delivery is MITRE ATT&CK T1027.004 (Obfuscated Files or Information: Compile After Delivery). Watch for csc.exe spawned by Office, script hosts (powershell.exe, wscript.exe, mshta.exe) or w3wp.exe, and for new .exe/.dll files written to %TEMP% or user folders right after; PowerShell `Add-Type` also invokes csc.exe and leaves temporary .cs/.cmdline files in %TEMP%. Check Sysmon EID 1 parent/command line and EID 11 file creation.
>

# purpose

Compiles C# source files into assemblies (exe, winexe, library or module) from the command line, primarily for .NET Framework projects. Options can also be supplied through response files; a default `csc.rsp` sits in the same directory as `csc.exe`.

# typical use cases

| usage | description |
| --- | --- |
| `csc -target:exe -out:MyExe.exe source1.cs source2.cs` | Build an executable from two source files (sample response-file line on Learn). |
| `csc @CustomOpts.RSP` | Read additional options and source files from a response file. |
| `csc -doc:DocFile.xml` | Generate an XML documentation file from `///` comments. |
| `csc -noconfig -nologo file.cs` | Compile without the default csc.rsp and without the copyright banner. |

# options

| option | description |
| --- | --- |
| `-doc:` | Generate XML doc file from `///` comments. |
| `-out:` | Specify the output assembly file. |
| `-platform:` | Specify the target platform CPU. |
| `-refout:` | Generate a reference assembly. |
| `-target:` | Specify the type of the output assembly (`exe`, `winexe`, `library` or `module`). |
| `-reference` / `-references` | Reference metadata from the specified assembly file or files. |
| `-addmodule` | Add a module (created with `target:module`) to this assembly. |
| `-link` | Embed metadata from the specified interop assembly files. |
| `-debug` | Emit (or don't emit) debugging information. |
| `-optimize` | Enable optimizations. |
| `-deterministic` | Produce byte-for-byte equivalent output from the same input source. |
| `-refonly` | Produce a reference assembly, instead of a full assembly, as the primary output. |
| `-warn` | Set warning level. |
| `-warnaserror` | Treat all warnings as errors. |
| `-warnaserror+` | Treat one or more warnings as errors. |
| `-warnaserror-` | Treat one or more warnings not as errors. |
| `-nowarn` | Set a list of disabled warnings. |
| `-ruleset` | Specify a ruleset file that disables specific diagnostics. |
| `-errorlog` | Specify a file to log all compiler and analyzer diagnostics. |
| `-reportanalyzer` | Report extra analyzer information, such as execution time. |
| `-checked` | Generate overflow checks. |
| `-unsafe` | Allow `unsafe` code. |
| `-define` | Define conditional compilation symbols. |
| `-langversion` | Specify language version such as `default` or `latest`. |
| `-nullable` | Enable nullable context, or nullable warnings. |
| `-publicsign` | Publicly sign the assembly (applies the public key without signing with the private key). |
| `-delaysign` | Delay-sign the assembly using only the public portion of the strong name key. |
| `-keyfile` | Specify a strong name key file. |
| `-keycontainer` | Specify a strong name key container. |
| `-highentropyva` | Enable high-entropy Address Space Layout Randomization (ASLR). |
| `-main` | Specify the type that contains the entry point. |
| `-pdb` | Specify debug information file name. |
| `-pathmap` | Specify a mapping for source path names output by the compiler. |
| `-appconfig` | Specify an application configuration file containing assembly binding settings. |
| `-lib` | Specify additional directories to search in for references. |
| `-fullpath` | Compiler generates fully qualified paths. |
| `-preferreduilang` | Specify the preferred output language name. |
| `-baseaddress` | Specify the base address for the library to be built. |
| `-checksumalgorithm` | Specify algorithm for calculating source file checksum stored in PDB. |
| `-codepage` | Specify the codepage to use when opening source files. |
| `-utf8output` | Output compiler messages in UTF-8 encoding. |
| `-filealign` | Specify the alignment used for output file sections. |
| `-errorendlocation` | Output line and column of the end location of each error. |
| `-nostdlib` | Don't reference the standard library (mscorlib.dll in .NET Framework). |
| `-subsystemversion` | Specify subsystem version of this assembly. |
| `-moduleassemblyname` | Name of the assembly that this module will be a part of. |
| `-reportivts` | Produce additional information on InternalsVisibleToAttribute information. |
| `@CustomOpts.RSP` | Read the specified response file for more options. |
| `-nologo` | Suppress compiler copyright message. |
| `-noconfig` | Don't auto include the CSC.RSP file. |
