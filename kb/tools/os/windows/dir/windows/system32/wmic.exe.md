---
created: 2026-11-29
fullpath: 'C:\Windows\System32\wmic.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - wmi
  - lolbin
  - deprecated
aliases:
  - wmic.exe
  - WMIC
  - WMI command-line utility
url:
  - https://learn.microsoft.com/windows/win32/wmisdk/wmic
  - https://learn.microsoft.com/windows-server/administration/windows-commands/wmic
  - https://learn.microsoft.com/windows/whats-new/deprecated-features
---

**fullpath**:C:\Windows\System32\wmic.exe

# description

`wmic.exe` is the WMI command-line (WMIC) utility, a command-line interface for Windows Management Instrumentation. It is deprecated since Windows 10 21H1 and superseded by Windows PowerShell for WMI; from August 2026 it is removed from Windows 11 24H2/25H2 and can't be re-added as a Feature on Demand, while on Windows Server 2025 it is a FoD. WMI itself is not affected.

## simple description

> ### 2026-11-29 Claude said
> WMIC is an old Windows command-line tool for querying and changing system information through WMI, for example listing processes, services, installed software or disks. It can also run commands on remote computers. Microsoft has deprecated it in favour of PowerShell CIM cmdlets, and newer Windows 11 builds no longer include it. On older systems and servers it is still common.
>
> **SOC NOTE**: Heavily abused living-off-the-land binary (MITRE ATT&CK T1047): remote execution via `/node: process call create`, discovery (T1082, T1057), shadow copy deletion `shadowcopy delete` (T1490), and XSL script execution via `/format:` (T1220). Look for wmic.exe in process creation events (4688 / Sysmon 1) with /node, call create, shadowcopy or /format:http; remote runs spawn children of WmiPrvSE.exe on the target.
>

# purpose

Performs WMI operations at the command prompt using aliases (friendly names for classes), verbs (ASSOC, CALL, CREATE, DELETE, GET, LIST, SET), global switches and commands (CLASS, PATH, CONTEXT, QUIT/EXIT). Without arguments it opens an interactive WMIC shell.

# typical use cases

| usage | description |
| --- | --- |
| `wmic process get name` | Retrieve the name property of all processes. |
| `wmic process list brief` | Show the core set of properties for processes. |
| `wmic service where caption="telnet" call startservice` | Execute a method on a selected instance. |
| `wmic process where name="calc.exe" delete` | Delete (terminate) matching instances. |
| `wmic environment create name="temp"; variablevalue="new"` | Create a new instance and set property values. |
| `wmic /output:c:\PathOutput.txt path Win32_SoundDevice get /value` | Query a WMI class directly and write output to a file. |
| `wmic context` | Display current values of all global switches. |
| `wmic logicaldisk` | Display properties of all logical disks. |

# options

| option | description |
| --- | --- |
| `ASSOC` | Return instances associated with an object; switches `/RESULTCLASS:`, `/RESULTROLE:`, `/ASSOCCLASS:`. |
| `CALL` | Execute a method. |
| `CREATE` | Create a new instance and set property values (cannot create a class). |
| `DELETE` | Delete the current instance or set of instances. |
| `GET` | Retrieve specific property values; switches `/VALUE`, `/ALL`, `/TRANSLATE:`, `/EVERY:`, `/FORMAT:`. |
| `LIST` | Show data (default verb); adverbs `BRIEF`, `FULL`, `INSTANCE`, `STATUS`, `SYSTEM`; switches `/TRANSLATE:`, `/EVERY:`, `/FORMAT:`. |
| `SET` | Assign values to properties. |
| `/NAMESPACE` | Namespace the alias uses; default `root\cimv2`. |
| `/ROLE` | Namespace WMIC looks in for aliases and other WMIC information. |
| `/NODE` | Comma-delimited computer names to run commands against; file names prefixed with `&`. |
| `/IMPLEVEL` | Impersonation level. |
| `/AUTHLEVEL` | Authentication level. |
| `/LOCALE` | Locale. |
| `/PRIVILEGES` | Enable or disable all privileges. |
| `/TRACE` | Display success or failure of all functions used to execute commands. |
| `/RECORD` | Record all output to an XML file. |
| `/INTERACTIVE` | Confirm delete commands (on/off). |
| `/FAILFAST` | Ping `/NODE` computers first and skip those that don't respond (on\|off\|timeout). |
| `/USER` | User name for accessing `/NODE` computers; not usable for the local computer. |
| `/PASSWORD` | Password for `/NODE` computers (visible on the command line). |
| `/OUTPUT` | Redirect all output to STDOUT, CLIPBOARD or a file, clearing the destination first. |
| `/APPEND` | Redirect output, appending to the destination. |
| `/AGGREGATE` | With LIST and GET /EVERY, wait for all nodes before displaying results (on/off). |
| `CLASS` | Escape alias mode to access WMI classes directly. |
| `PATH` | Escape alias mode to access WMI instances directly. |
| `CONTEXT` | Display current values of all global switches. |
| `QUIT` / `EXIT` | Exit WMIC. |
