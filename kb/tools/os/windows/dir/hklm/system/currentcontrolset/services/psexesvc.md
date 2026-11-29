---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Services\PSEXESVC'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - service
  - sysinternals
  - lateral-movement
aliases:
  - "PSEXESVC"
  - "PsExec service"
url:
  - https://learn.microsoft.com/sysinternals/downloads/psexec
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Services\PSEXESVC

# description

Service registration key for the remote service used by Sysinternals PsExec, a light-weight telnet replacement from the PsTools suite that executes processes on other systems without manually installing client software. Learn documents the `-r` option, which specifies the name of the remote service to create or interact with; the default service name itself is not stated on Learn. Related PsTools include PsService and PsKill.

## simple description

> ### 2026-11-29 Claude said
> When someone runs PsExec against a computer, PsExec copies a small service program to the target and registers it as a Windows service, by default named PSEXESVC. This registry key is that service's configuration (image path, start type, account). The service lets PsExec run commands on the remote machine and is normally removed when the session ends. Its presence or traces show that PsExec, or a clone such as Impacket's psexec, was used against the host.
>
> **SOC NOTE**: Classic lateral-movement artifact (T1569.002 Service Execution, T1021.002 SMB/Windows Admin Shares). Look for System Event ID 7045 (service installed) and 7036, Security 4697, `PSEXESVC.exe` in `C:\Windows`, named pipes `\PSEXESVC-*`, and Prefetch entries. A renamed service (via `-r`) or randomly named services with similar behaviour indicate evasion. Leftover keys survive if the session crashed.
>

# purpose

Registers the remote service PsExec creates on the target system to execute processes there. Learn notes that PsExec can run processes in the System account (`-s`), that the password and command are encrypted in transit, and that `-r` changes the remote service name.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services\PSEXESVC"` | List the key's values. |
| `psexec \\computer -r servicename cmd` | Run PsExec with a custom remote service name instead of the default. |
