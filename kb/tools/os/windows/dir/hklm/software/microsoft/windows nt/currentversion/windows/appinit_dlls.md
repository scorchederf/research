---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - persistence
  - dll
aliases:
  - AppInit_DLLs
url:
  - https://learn.microsoft.com/windows/win32/dlls/secure-boot-and-appinit-dlls
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs

# description

The AppInit_DLLs infrastructure lets custom DLLs be loaded into the address space of every interactive application. Starting in Windows 8 it is disabled when Secure Boot is enabled, and its use is a Windows desktop app certification failure.

## simple description

> ### 2026-11-29 Claude said
> AppInit_DLLs is a registry value that lists DLLs Windows loads into every process that loads user32.dll. It was designed to let software hook system APIs. It only takes effect when `LoadAppInit_DLLs` is 1 and is ignored on systems with Secure Boot enabled. Very few legitimate programs still use it.
>
> **SOC NOTE**: Classic persistence and privilege escalation technique (MITRE ATT&CK T1546.010 AppInit DLLs). Any non-empty value, or `LoadAppInit_DLLs` set to 1, is worth investigating; also check the WOW6432Node equivalent. Monitor registry writes (Sysmon Event ID 13) and DLL loads from unusual paths.
>

# purpose

Applications and malicious software both use AppInit DLLs to hook APIs: once the DLL is loaded it can hook a well-known system API and implement alternate functionality. Only a small set of modern legitimate applications use it while many malware families do, and even legitimate AppInit DLLs can cause deadlocks and performance problems, so the mechanism is not recommended.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs"` | List the key's values. |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Windows" /v AppInit_DLLs` | Show the AppInit_DLLs value under the Windows key. |
