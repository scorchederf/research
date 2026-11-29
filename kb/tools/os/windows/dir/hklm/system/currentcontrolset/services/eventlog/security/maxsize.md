---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Services\EventLog\Security\MaxSize'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - eventlog
  - security
aliases:
  - "MaxSize"
  - "Security log maximum size"
url:
  - https://learn.microsoft.com/windows/win32/eventlog/eventlog-key
  - https://learn.microsoft.com/windows/win32/eventlog/event-sources
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-eventlogservice
  - https://learn.microsoft.com/azure/governance/policy/samples/guest-configuration-baseline-windows
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Services\EventLog\Security\MaxSize

# description

`MaxSize` is a REG_DWORD registry value under the Security log's Eventlog key that sets the maximum size, in bytes, of the Security event log file. It belongs to the Event Log service configuration; the related policy setting "Specify the maximum log file size (KB)" in EventLog.admx writes to `Software\Policies\Microsoft\Windows\EventLog\Security` instead. Related values are `Retention` and `File`.

## simple description

> ### 2026-11-29 Claude said
> This registry value controls how large the Security event log is allowed to grow before old events are overwritten or new ones are dropped. The Security log holds logon, privilege and audit events. A small size means evidence rolls off quickly on busy systems. Group Policy can override the local value with its own setting.
>
> **SOC NOTE**: Shrinking the Security log or tampering with its size/retention is a defense-evasion technique (T1562.002 Disable Windows Event Logging, T1070.001 Clear Windows Event Logs). Registry auditing (Event ID 4657) or Sysmon Event 13 on this value, and a Security log that only covers a few hours, are red flags. Security baselines recommend at least 196,608 KB via policy.
>

# purpose

Sets the maximum Security log file size. Learn says the value must be a multiple of 64K for System, Application or Security logs and that the default is 1 MB (the policy CSP notes the Log Properties dialog default of 20 MB for Security). When the log is full, behaviour depends on `Retention`.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `MaxSize` | REG_DWORD | Maximum size, in bytes, of the log file; multiple of 64K for System, Application or Security; default 1MB. |
| `Retention` | REG_DWORD | 0 (default) always overwrites records; nonzero or 0xFFFFFFFF never overwrites, so the log must be cleared manually when full. |
| `File` | REG_SZ / REG_EXPAND_SZ | Fully qualified path of the log file; defaults to `%SystemRoot%\system32\winevt\logs\` plus a name based on the key. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services\EventLog\Security" /v MaxSize` | Show the MaxSize value. |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Security" /v MaxSize` | Show the policy-configured maximum size (KB). |
