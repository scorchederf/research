---
created: 2026-11-29
fullpath: 'HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - explorer
  - forensics
aliases:
  - "UserAssist"
url:
  - https://learn.microsoft.com/windows/win32/shell/about-user-profiles
---

**fullpath**:HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> UserAssist is a per-user registry key where Windows Explorer records programs and shortcuts the user launched through the GUI (Start menu, desktop, Explorer). Entries live under GUID subkeys in a `Count` key, with value names ROT13-encoded. Each value stores a run count, focus time and the last execution timestamp. It is used to drive features like the frequently used programs list.
>
> **SOC NOTE**: Strong evidence of GUI program execution by a specific user (supports T1204 User Execution investigations): decode the ROT13 names to see tools like mimikatz, psexec or rclone and when they were last run. Programs started from cmd/PowerShell are not recorded. Attackers may wipe it (T1070 Indicator Removal); parse it from NTUSER.DAT with tools such as RegRipper or Registry Explorer.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |
| backing file | `NTuser.dat` (loaded at logon and mapped to HKEY_CURRENT_USER) |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist"` | List the key's values. |
| `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist" /s` | List all GUID subkeys and their Count values. |
