---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - winlogon
  - persistence
aliases:
  - Shell
  - Winlogon Shell
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/user-profiles-and-logon/cannot-log-on-windows
  - https://learn.microsoft.com/troubleshoot/windows-client/system-management-components/task-scheduler-task-only-runs-in-background
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-winlogon
  - https://learn.microsoft.com/windows/win32/secauthn/winlogon-states
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell

# description

`Shell` is a REG_SZ value under the Winlogon key that names the Windows default shell program that Winlogon loads at logon, normally `explorer.exe`. It sits alongside `Userinit` (`C:\windows\system32\userinit.exe`). An alternate shell can also be specified per user through the `ADMX_WinLogon/CustomShell` policy.

## simple description

> ### 2026-11-29 Claude said
> This registry value tells Windows which program to start as the desktop "shell" after a user logs on. On a normal system it is just `explorer.exe`, which draws the taskbar, Start menu and desktop. Kiosks or special systems may change it to another app. If it points to something wrong or missing, the user may be logged off right after logging on.
>
> **SOC NOTE**: Anything other than `explorer.exe` (for example `explorer.exe, C:\path\evil.exe`) is a classic persistence technique: MITRE ATT&CK T1547.004 (Winlogon Helper DLL / Shell). Check both HKLM and HKCU `...\Winlogon\Shell`, monitor modifications with Sysmon Event 13 or Security 4657, and review the SOFTWARE hive offline in forensics.
>

# purpose

Winlogon searches this value (and `Userinit`) to load the default shell when a user logs on. If the value is wrong or the file has been deleted (Microsoft notes this can be done by spyware), Windows logs on and immediately logs off; the fix is to set `Shell = explorer.exe`, and if that does not resolve it, the machine should be considered compromised. A Sysprep issue where a path and trailing comma were left in the value caused scheduled tasks to run only in the background; the value should read exactly `Explorer.exe`.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `Shell` | REG_SZ | Default shell started by Winlogon at logon; should be `explorer.exe`. |
| `Userinit` | REG_SZ | User initialisation program, `C:\windows\system32\userinit.exe`, loaded together with the shell. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Shell` | Show the Shell value (Shell is a value of the Winlogon key). |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Shell"` | Query the path as given (succeeds only if a subkey of that name exists). |
