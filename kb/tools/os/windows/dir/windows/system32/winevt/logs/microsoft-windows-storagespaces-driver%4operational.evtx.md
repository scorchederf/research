---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-StorageSpaces-Driver%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - storage-spaces
aliases:
  - Microsoft-Windows-StorageSpaces-Driver%4Operational.evtx
  - Microsoft-Windows-StorageSpaces-Driver/Operational
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-StorageSpaces-Driver%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the event log for the Storage Spaces driver, the Windows feature that pools several physical disks into virtual disks with mirroring or parity. It records problems such as a disk losing communication, a pool or virtual disk becoming degraded, or a repair starting. The '%4' in the file name stands for '/', so the channel is Microsoft-Windows-StorageSpaces-Driver/Operational. It mainly matters on file servers and Storage Spaces Direct clusters.
>
> **SOC NOTE**: Mostly operational, but disks being removed from a pool or virtual disks being detached or deleted can point to sabotage or impact activity (T1485, T1561). Use it alongside the System log to build a timeline of storage failures during an incident.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_


