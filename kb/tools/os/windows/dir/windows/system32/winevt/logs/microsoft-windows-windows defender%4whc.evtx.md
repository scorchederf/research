---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Windows Defender%4WHC.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - event-log
  - defender
aliases:
  - Microsoft-Windows-Windows Defender%4WHC.evtx
  - Microsoft-Windows-Windows Defender/WHC
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Windows Defender%4WHC.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the event log file for the `Microsoft-Windows-Windows Defender/WHC` channel. The `%4` in the file name stands for the `/` in the channel name. It sits next to the better-known `Windows Defender%4Operational.evtx`. The WHC channel is generally associated with Windows Defender health/status reporting and is usually small or empty.
>
> **SOC NOTE**: Rarely used for detection; the main Defender evidence is in the Operational channel (1116/1117 detections, 5001 RTP disabled, 5007 config changes). Still collect it in triage because clearing or deleting Defender log files is a defense-evasion signal (MITRE ATT&CK T1070.001 Clear Windows Event Logs).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_


