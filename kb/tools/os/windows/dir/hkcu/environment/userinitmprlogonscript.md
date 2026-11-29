---
created: 2026-11-29
fullpath: 'HKCU\Environment\UserInitMprLogonScript'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - persistence
aliases:
  - UserInitMprLogonScript
url:
  - https://learn.microsoft.com/windows/win32/cimwin32prov/win32-environment
  - https://learn.microsoft.com/windows/win32/sysinfo/predefined-keys
  - https://learn.microsoft.com/powershell/scripting/samples/working-with-registry-entries
---

**fullpath**:HKCU\Environment\UserInitMprLogonScript

# description

`HKCU\Environment` holds the current user's environment variables; Win32_Environment returns variables found under `HKEY_USERS\<user>\Environment`. The `UserInitMprLogonScript` value itself is not described on Microsoft Learn.

## simple description

> ### 2026-11-29 Claude said
> UserInitMprLogonScript is a value under the user's Environment registry key that Windows (userinit.exe) runs as a logon script when the user signs in. It was meant for legacy network logon scripts. Any user can set it for themselves without admin rights. Whatever command or script path is stored here runs every time that user logs on.
>
> **SOC NOTE**: Well-known persistence technique: MITRE ATT&CK T1037.001 Boot or Logon Initialization Scripts: Logon Script (Windows), used by APT28 and others. Hunt for registry writes to this value (Sysmon Event ID 13, Security 4657) and for processes spawned by userinit.exe at logon. It is rarely set legitimately, so any value present deserves review.
>

# purpose

`HKEY_CURRENT_USER` stores the current user's preferences, including the settings of environment variables; the `Environment` subkey contains per-user environment variables (for example the `Path` entry).

# hive

| property | value |
| --- | --- |
| hive | HKCU (maps to the user branch in HKU) |
| scope | per-user |
| backing file | Ntuser.dat |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Environment\UserInitMprLogonScript"` | List the key's values. |
| `reg query "HKCU\Environment" /v UserInitMprLogonScript` | Show only the UserInitMprLogonScript value under the Environment key. |
| `Get-ItemProperty -Path HKCU:\Environment` | List all per-user environment variable entries with PowerShell. |
