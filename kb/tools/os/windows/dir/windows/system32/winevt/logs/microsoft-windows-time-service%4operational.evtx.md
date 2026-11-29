---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Time-Service%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - w32time
aliases:
  - 'Microsoft-Windows-Time-Service%4Operational.evtx'
  - 'Microsoft-Windows-Time-Service/Operational'
  - 'Windows Time for Traceability'
url:
  - https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-for-traceability
  - https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-service-top
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Time-Service%4Operational.evtx

# description

Event log file for the `Time-Service/Operational` channel of the Windows Time service (W32Time), introduced in Windows 10 1703 and Windows Server 2016 1709 for UTC traceability. Related tool: `w32tm.exe`.

## simple description

> ### 2026-11-29 Claude said
> This log records what the Windows Time service does to the system clock: service start/stop, which NTP servers it uses, and when the time or clock rate was changed. It exists so organisations can prove their clocks were accurate for compliance. It is enabled by default on Windows 10/11 and Server 2016+. Each event includes UTC time and system tick count.
>
> **SOC NOTE**: Event 261 (system time set) and 263/265 help detect timestomping of the whole system clock or tampering with time sources (ATT&CK T1070.006 Timestomp, T1124 System Time Discovery context) and explain gaps or skews in other logs. Correlate with Security 4616 (system time changed).
>

# purpose

Learn: the logs answer whether the system clock was altered, whether the clock frequency was modified and whether the Windows Time service configuration was modified. No configuration is required; the logs are enabled by default under Applications and Services Log\Microsoft\Windows\Time-Service\Operational.

| event ID | description |
| --- | --- |
| `257` | Service start: logs current UTC time, tick count, W32Time and provider configuration, clock rate. Not throttled. |
| `258` | Service stop: current UTC time and tick count. Not throttled. |
| `259` | NTP Client provider periodic status: time sources and chosen reference server. Every 8 hours. |
| `260` | Time service configuration and status. Every 8 hours. |
| `261` | System time set using the SetSystemTime API. Not throttled. |
| `262` | System clock frequency adjusted beyond TimeAdjustmentAuditThreshold (default 800 ppm). |
| `263` | Change in time service settings or loaded time providers. Not throttled. |
| `264` | Change in state of NTP Client time sources. At most once every 5 minutes. |
| `265` | Time source or stratum number changes. Not throttled. |
| `266` | Time resynchronization requested. At most once every 5 minutes. |


