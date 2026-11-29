---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - winlogon
  - persistence
aliases:
  - 'Userinit'
  - 'Userinit.exe'
url:
  - https://learn.microsoft.com/windows/win32/secauthn/msgina-dll-features
  - https://learn.microsoft.com/troubleshoot/windows-server/user-profiles-and-logon/cannot-log-on-windows
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit

# description

`Userinit` is a value under the Winlogon key that tells Winlogon which program to run when a user logs on; the default data is `C:\windows\system32\userinit.exe`. Userinit.exe sets up the user's environment and then starts the shell programs listed in the `Shell` value (Explorer by default).

## simple description

> ### 2026-11-29 Claude said
> Userinit is a registry value (not a real key) under Winlogon that lists the program(s) Windows runs right after a user logs on. Normally it is `C:\Windows\system32\userinit.exe,` with a trailing comma. Userinit.exe restores network drives, applies profile settings, runs logon scripts and then launches Explorer. If the value is wrong or the file is missing, users are logged off immediately after signing in.
>
> **SOC NOTE**: Classic persistence point (MITRE ATT&CK T1547.004 Winlogon Helper DLL): malware appends an extra executable after the comma so it runs at every logon in the user's context. Baseline the value, alert on Sysmon 13 / Security 4657 changes, and check Autoruns output. Learn notes that if fixing Shell/Userinit doesn't resolve a logon loop the machine should be considered compromised.
>

# purpose

Userinit.exe is executed by MSGina.dll/Winlogon after logon, runs in the newly logged-on user's context on the application desktop, restores network uses, establishes profile settings such as fonts and screen colors, runs logon scripts and then executes the user shell programs from the `Shell` value. Winlogon reads Explorer.exe and Userinit.exe from `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon`.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `Userinit` | | Program run at logon; correct data is `C:\windows\system32\userinit.exe`. |
| `Shell` | | Sibling value: comma-separated list of shell programs Userinit.exe runs; correct data is `explorer.exe`. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Userinit` | Show the Userinit value data. |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v Shell` | Show the Shell value data. |
