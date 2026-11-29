---
created: 2026-11-29
fullpath: 'HKCU\Software\Classes\mscfile\shell\open\command'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - file-association
aliases:
  - command
  - mscfile
url:
  - https://learn.microsoft.com/windows/win32/shell/fa-file-types
  - https://learn.microsoft.com/windows/win32/shell/fa-verbs
  - https://learn.microsoft.com/windows/win32/sysinfo/merged-view-of-hkey-classes-root
  - https://learn.microsoft.com/windows/win32/sysinfo/hkey-classes-root-key
---

**fullpath**:HKCU\Software\Classes\mscfile\shell\open\command

# description

This key would hold the per-user command line for the `open` verb of the `mscfile` ProgID (Microsoft Management Console .msc files). Learn documents the general mechanism: file type registrations under `HKCU\Software\Classes` are visible to the current user only, and they take precedence over `HKLM\Software\Classes` in the merged HKEY_CLASSES_ROOT view. The mscfile ProgID itself is not described on Learn.

## simple description

> ### 2026-11-29 Claude said
> mscfile is the file type for .msc MMC snap-in consoles such as eventvwr.msc and compmgmt.msc. Normally its open command lives only in HKLM (mmc.exe "%1"). A copy under HKCU overrides it for that user, and any user can write there without admin rights.
>
> **SOC NOTE**: Classic UAC bypass (T1548.002): eventvwr.exe auto-elevates and launches the mscfile open command, so setting this key's default value to an attacker command yields high-integrity execution (Enigma0x3 "eventvwr" bypass), also used for persistence (T1546.001). This key should normally not exist in HKCU; any value here is highly suspicious. Watch Sysmon Event 12/13 and eventvwr.exe spawning unexpected children.
>

# purpose

- To register a file type for the current user only, create an entry under `HKEY_CURRENT_USER\Software\Classes`.
- A verb key (here `open`) has a `command` subkey whose default value is the command line, for example `"My Program.exe" "%1"`; quote any element that may contain spaces.
- The merged HKEY_CLASSES_ROOT view includes all subkeys of `HKCU\Software\Classes` and only HKLM subkeys that do not duplicate them, so a user entry overrides the machine entry.
- After changing an association, call `SHChangeNotify` with `SHCNE_ASSOCCHANGED`.

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |

# values

| value name | type | description |
| --- | --- | --- |
| `(Default)` | REG_SZ | Command line used to carry out the verb (for example `"My Program.exe" "%1"`). |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Classes\mscfile\shell\open\command"` | List the key's values. |
