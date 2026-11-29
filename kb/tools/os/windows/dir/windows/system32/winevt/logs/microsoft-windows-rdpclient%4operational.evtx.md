---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-RDPClient%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - eventlog
  - rdp
  - file
aliases:
  - 'Microsoft-Windows-RDPClient%4Operational.evtx'
  - 'Microsoft-Windows-RDPClient/Operational'
url:
  []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-RDPClient%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is an event log file for the Remote Desktop client side (outbound RDP) on newer Windows builds, stored with the other .evtx logs in the winevt\Logs folder. The `%4` in the file name stands for a `/`, so the channel name is `Microsoft-Windows-RDPClient/Operational`. It records connections that this machine's Remote Desktop client (mstsc.exe and related components) makes to other computers. It is closely related to the older and better known `Microsoft-Windows-TerminalServices-RDPClient/Operational` log.
>
> **SOC NOTE**: Outbound RDP records show lateral movement originating from this host (MITRE ATT&CK T1021.001 Remote Desktop Protocol): which servers a compromised account connected to and when. Correlate with the TerminalServices-RDPClient log (event 1024 = connection attempt, 1102 = destination IP), Security 4648 explicit credential logons, and the destination's RemoteConnectionManager/LocalSessionManager logs. Clearing or missing records may indicate log tampering (T1070.001).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
