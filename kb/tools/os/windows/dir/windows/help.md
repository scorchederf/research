---
created: 2026-11-29
fullpath: 'C:\Windows\Help'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - windows
aliases:
  - Help
  - "%windir%\\help"
url:
  - https://learn.microsoft.com/windows/win32/shell/handling-online-help
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-help
---

**fullpath**:C:\Windows\Help

# description

`%windir%\Help` is the Windows help directory. The WinHelp function looks in the help directory for a help file when no path is given, and the ADMX_Help policy uses `%windir%\help` as an example of a trusted folder for HTML Help (.chm) files.

## simple description

> ### 2026-11-29 Claude said
> C:\Windows\Help is the folder where Windows keeps its built-in help content, such as .chm (compiled HTML Help) and older .hlp files, plus help resources for system components. Programs that open help without a full path can find files here. It is a normal, mostly static folder that changes only with Windows updates or feature installs.
>
> **SOC NOTE**: Writing requires admin rights, so new or modified files here (especially .chm, .exe, .dll or scripts) are suspicious. Malicious .chm files opened with hh.exe are a known execution technique (MITRE ATT&CK T1218.001 Compiled HTML File); attackers may also hide payloads in system-looking folders (T1036.005). Compare file hashes and timestamps against a clean baseline.
>

# purpose

When an application calls WinHelp with a help file name but no path, WinHelp looks for the file in the help directory or in a directory on the PATH. The HelpQualifiedRootDir policy can restrict certain HTML Help commands to .chm files in specified folders, for example `%windir%\help`; Learn recommends adding only folders that require administrative privileges.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
