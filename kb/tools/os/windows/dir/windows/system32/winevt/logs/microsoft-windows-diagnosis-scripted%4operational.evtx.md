---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Diagnosis-Scripted%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - troubleshooting
aliases:
  - Microsoft-Windows-Diagnosis-Scripted%4Operational.evtx
  - Microsoft-Windows-Diagnosis-Scripted/Operational
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Diagnosis-Scripted%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

## simple description

> ### 2026-11-29 Claude said
> This log records runs of Windows scripted troubleshooters (troubleshooting packs, .diagcab files and the built-in troubleshooters launched by msdt.exe / sdiagnhost.exe). Each time a troubleshooter runs, events note which pack ran, its path and the outcome. The '%4' in the file name stands for '/'. Normally it shows occasional user-initiated troubleshooter runs.
>
> **SOC NOTE**: Very relevant for MSDT abuse such as Follina (CVE-2022-30190), and for malicious .diagcab files, where an attacker gets code run through the troubleshooting host (T1218). Event IDs such as 101 and 102 (per community references) record the troubleshooting pack path and execution, which can reveal packs loaded from temp or remote locations. Correlate with sdiagnhost.exe child processes.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_


