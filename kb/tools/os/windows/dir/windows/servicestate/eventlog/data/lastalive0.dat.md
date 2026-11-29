---
created: 2026-11-29
fullpath: 'C:\Windows\ServiceState\EventLog\Data\lastalive0.dat'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - eventlog
aliases:
  - lastalive0.dat
url:
---

**fullpath**:C:\Windows\ServiceState\EventLog\Data\lastalive0.dat

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> lastalive0.dat (with its partner lastalive1.dat) is a small state file written by the Windows Event Log service. The service periodically records a "last alive" timestamp here as a heartbeat. After an unexpected shutdown, Windows uses it to estimate when the system was last running, which feeds the "previous system shutdown was unexpected" event. It is a normal system file.
>
> **SOC NOTE**: The heartbeat timestamp can help establish when a system was last running before a crash or hard power-off, and relates to System Event IDs 6008 and 41. Tampering with or stopping the Event Log service (MITRE ATT&CK T1562.002 Disable Windows Event Logging) can leave gaps visible when comparing these timestamps with event log records.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
