---
created: 2026-11-29
fullpath: 'HKCU\Software\Classes\ms-settings\shell\open\command'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - uac-bypass
  - defense-evasion
aliases:
  - ms-settings
url:
  - https://learn.microsoft.com/windows/win32/sysinfo/hkey-classes-root-key
---

**fullpath**:HKCU\Software\Classes\ms-settings\shell\open\command

# description

A per-user class registration key for the `ms-settings` protocol's open command under `HKCU\Software\Classes`. Microsoft Learn documents how `HKCU\Software\Classes` overrides `HKLM\Software\Classes` in the merged HKCR view, but not this specific key.

## simple description

> ### 2026-11-29 Claude said
> `ms-settings:` is the URI scheme that opens the Windows Settings app. Windows normally registers it machine-wide; this per-user key does not exist by default. If it is created, its default value (and `DelegateExecute`) override how the protocol is launched for that user. Auto-elevating binaries such as fodhelper.exe and computerdefaults.exe open ms-settings, so whatever command is placed here runs when they start.
>
> **SOC NOTE**: Classic UAC bypass (MITRE ATT&CK T1548.002 Bypass User Account Control, T1546.001 Change Default File Association): attacker writes a command here plus an empty `DelegateExecute`, launches fodhelper.exe, and gets a high-integrity process without a prompt. Any existence of this key is suspicious; correlate with Sysmon registry events and fodhelper/computerdefaults spawning cmd or powershell.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

The `HKEY_CURRENT_USER\Software\Classes` key contains class settings that apply only to the interactive user, and HKCR merges them with `HKEY_LOCAL_MACHINE\Software\Classes`; user-specific settings have priority over the default settings. The `ms-settings` protocol handler under this key is not documented on Microsoft Learn.

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Classes\ms-settings\shell\open\command"` | List the key's values. |
