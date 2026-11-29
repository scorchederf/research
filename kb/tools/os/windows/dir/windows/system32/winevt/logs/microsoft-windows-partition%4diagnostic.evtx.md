---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Partition%4Diagnostic.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - eventlog
aliases:
  - Microsoft-Windows-Partition%4Diagnostic.evtx
  - Microsoft-Windows-Partition/Diagnostic
url:
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Partition%4Diagnostic.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the event log file for the Microsoft-Windows-Partition/Diagnostic channel; %4 in the file name stands for the / in the channel name. The partition manager (partmgr.sys) writes events here when disks are enumerated or attached, typically Event ID 1006, which includes the disk's manufacturer, model, serial number, size and raw partition table/MBR/VBR bytes. It shows up in Event Viewer under Applications and Services Logs > Microsoft > Windows > Partition.
>
> **SOC NOTE**: A strong forensic artifact for USB and external storage usage (T1052.001 exfiltration over USB, T1091 removable media), recording device serials and connect times even after other USB artifacts are cleared. Event 1006 VBR data can reveal volume serial numbers to tie LNK files and jump lists to a specific device. Clearing this log (T1070.001) removes that history.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
