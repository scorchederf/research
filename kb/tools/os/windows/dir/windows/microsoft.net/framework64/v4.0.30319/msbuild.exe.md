---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - dotnet
  - lolbin
aliases:
  - MSBuild.exe
  - MSBuild
  - Microsoft Build Engine
url:
  - https://learn.microsoft.com/visualstudio/msbuild/msbuild-command-line-reference?view=visualstudio
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe

# description

MSBuild.exe builds project and solution files, with switches controlling targets, properties, parallelism and logging. This copy is the 64-bit build engine that ships with the .NET Framework 4.x in the Framework64 directory; newer versions ship with Visual Studio and the .NET SDK, where `dotnet build`, `dotnet publish` and `dotnet msbuild` pass the same switches to MSBuild.

## simple description

> ### 2026-11-29 Claude said
> MSBuild is Microsoft's build engine: it reads XML project files (.csproj, .proj, .sln) and runs the tasks in them to compile code. A copy is present on every Windows system with .NET Framework 4, even without Visual Studio. Project files can contain inline tasks with C# code that MSBuild compiles and runs in memory. On non-developer machines it should almost never run.
>
> **SOC NOTE**: Well-known LOLBin, MITRE ATT&CK T1127.001 (Trusted Developer Utilities Proxy Execution: MSBuild). Attackers drop a .xml/.csproj with an inline task (CodeTaskFactory/RoslynCodeTaskFactory) to execute shellcode or C# under a signed Microsoft binary, bypassing AppLocker/WDAC allowlisting. Hunt for MSBuild.exe started by Office, wscript/cscript, mshta, WMI or from %TEMP%/user folders, with unusual project file extensions, network connections, or child processes; also watch for MSBuild loading clr/jit and making outbound connections.
>

# purpose

Builds the targets in the specified project or solution file; if none is specified, MSBuild searches the current directory for a file whose extension ends in "proj". Every switch works as `-switch` or `/switch` and switches are not case-sensitive. Visual Studio 17.12+ also supports `.slnx` solutions.

# typical use cases

| usage | description |
| --- | --- |
| `MSBuild.exe MyProject.proj -t:rebuild` | Build the `rebuild` target of MyProject.proj. |
| `msbuild myproject.proj -maxcpucount:3` | Build with three concurrent MSBuild processes. |
| `msbuild.exe -?` | Display usage information. |
| `msbuild myfile.proj -flp:FileLogger,Microsoft.Build;logfile=MyLog.log;append=true` | Log to a file, appending to an existing log. |
| `-flp1:logfile=errors.txt;errorsonly -flp2:logfile=warnings.txt;warningsonly` | Write separate log files for errors and warnings. |
| `-bl:output.binlog` | Serialize all build events to a binary log. |

# options

| option | description |
| --- | --- |
| `ProjectFile` | Project or solution file to build; if omitted, the current directory is searched for a *proj file. |
| `-detailedSummary[:{True or False}]` / `-ds` | Show detailed information at the end of the log about configurations built and node scheduling. |
| `-getItem:{itemName,...}` | Write out item values after evaluation without building (or after the build with `-targets`/`-getTargetResult`). |
| `-getProperty:{propertyName,...}` | Write out property values after evaluation without building (or after the build). |
| `-getTargetResult:{targetName,...}` | Write out the output values of the specified targets. |
| `-graphBuild[:{True or False}]` / `-graph` | Construct and build a project graph, building references first. Requires MSBuild 16+. |
| `-help` / `/?` / `-h` | Display usage information. |
| `-ignoreProjectExtensions:{extensions}` / `-ignore` | Ignore the listed extensions when choosing the project file. |
| `-inputResultsCaches[:{cacheFile; ...}]` / `-irc` | Input cache files to read build results from; sets `-isolateProjects` to True. |
| `-interactive[:{True or False}]` | Allow build actions to interact with the user; not for automated scenarios. |
| `-isolateProjects[:{True, MessageUponIsolationViolation, False}]` / `-isolate` | Build each project in isolation; requires a statically discoverable project graph. |
| `-lowPriority[:{True or False}]` / `-low` | Run MSBuild at low process priority. |
| `-maxCpuCount[:{number}]` / `-m` | Maximum concurrent build processes; default 1, no value means number of processors. |
| `-multiThreaded[:{True or False}]` / `-mt` | Enable multithreaded in-process task execution for opted-in tasks. Requires MSBuild 18.4+. |
| `-noAutoResponse` / `-noautorsp` | Don't automatically include MSBuild.rsp or Directory.Build.rsp files. |
| `-nodeReuse:{value}` / `-nr` | Enable (True, default) or disable reuse of MSBuild nodes after the build. |
| `-nologo` | Don't display the startup banner or copyright message. |
| `-preprocess[:{filepath}]` / `-pp` | Output a single aggregated project file with all imports inlined; the project isn't built. |
| `-outputResultsCache[:{cacheFile}]` / `-orc` | Write build result caches to a file at the end of the build; sets `-isolateProjects` to True. |
| `profileEvaluation:{file}` | Profile MSBuild evaluation and write results to a file (Markdown if .md, otherwise tab-separated). |
| `-property:{name}={value}` / `-p` | Set or override project-level properties; separate multiple with semicolons or commas. |
| `-restore` / `-r` | Run the `Restore` target before the actual targets. |
| `-restoreProperty:{name}={value}` / `-rp` | Set properties used only during restore. |
| `-target:{targets}` / `-t` | Build the specified targets instead of the project's DefaultTargets. |
| `-targets[:{file}]` / `-ts` | Write the list of available targets to a file or output without building. |
| `-toolsVersion:{version}` / `-tv` | Specify a custom toolset (tasks, targets and tools). |
| `-validate:[{schema}]` / `-val` | Validate the project file against the default or specified schema, then build. |
| `-verbosity:{level}` / `-v` | Log verbosity: `q[uiet]`, `m[inimal]`, `n[ormal]` (default), `d[etailed]`, `diag[nostic]`. |
| `-version` / `-ver` | Display version information only; the project isn't built. |
| `@{file}` | Insert command-line switches from a response file. |
| `-warnAsError[:{code; ...}]` / `-err` | Treat listed warning codes (or all warnings) as errors. |
| `-warnNotAsError[:{code; ...}]` / `-noerr` | Warning codes not promoted to errors when all warnings are errors. MSBuild 17.0+. |
| `-warnAsMessage[:{code; ...}]` / `-noWarn` | Treat listed warning codes as low-importance messages. |
| `-binaryLogger[:[LogFile=]{output.binlog}[;ProjectImports=None,Embed,ZipFile]]` / `-bl` | Serialize all build events to a compressed binary log (default msbuild.binlog); ProjectImports controls embedding of project sources. |
| `-consoleLoggerParameters:{parameters}` / `-clp` | Parameters for the console logger, e.g. PerformanceSummary, Summary, NoSummary, ErrorsOnly, WarningsOnly, ShowTimestamp, Verbosity. |
| `-distributedFileLogger` / `-dfl` | Log each MSBuild node's output to its own file (MSBuild{NodeId}.log). |
| `-distributedLogger:{central logger},{forwarding logger}` / `-dl` | Attach a different logger instance to each node. |
| `-fileLogger[{number}]` / `-fl` | Log build output to msbuild.log (or msbuild<n>.log for n 1-9) in the current directory. |
| `-fileLoggerParameters[{number}]:{parameters}` / `-flp` | Extra parameters for file loggers: console logger parameters plus LogFile, Append, Encoding. |
| `-logger:logger` / `-l` | Logger to use, as `[LoggerClass,]LoggerAssembly[;LoggerParameters]`. |
| `-noConsoleLogger` / `-noconlog` | Disable the default console logger. |
| `-terminalLogger[:auto,on,off]` / `-tl` | Enable or disable the terminal logger for live, project-organized console output. MSBuild 17.8+. |
