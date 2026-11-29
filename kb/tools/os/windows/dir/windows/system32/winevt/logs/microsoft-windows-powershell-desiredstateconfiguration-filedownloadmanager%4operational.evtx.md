---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - eventlog
  - dsc
aliases:
  - Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager/Operational
url:
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-PowerShell-DesiredStateConfiguration-FileDownloadManager%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the event log file for the Operational channel of the PowerShell Desired State Configuration (DSC) File Download Manager. DSC can pull configurations and resource modules from a pull server (HTTP or SMB share), and this component records those download attempts, successes and failures. The `%4` in the file name stands for the `/` in the channel name. On most machines that do not use DSC pull mode the log is empty.
>
> **SOC NOTE**: DSC can be abused to run code as SYSTEM and persist (MITRE ATT&CK T1059.001, T1546); entries showing downloads from unknown pull servers or shares, or unexpected module downloads, are worth investigating together with the `Microsoft-Windows-DSC/Operational` log.
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
