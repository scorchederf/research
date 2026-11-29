---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Kerberos-Key-Distribution-Center%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - event-log
  - kerberos
  - domain-controller
aliases:
  - Microsoft-Windows-Kerberos-Key-Distribution-Center%4Operational.evtx
  - Microsoft-Windows-Kerberos-Key-Distribution-Center/Operational
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Kerberos-Key-Distribution-Center%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the event log file for the `Microsoft-Windows-Kerberos-Key-Distribution-Center/Operational` channel on domain controllers. The `%4` replaces the `/` in the channel name. The KDC is the domain controller service that hands out Kerberos tickets (TGTs and service tickets). Most classic KDC errors go to the System log, while this channel holds extra operational KDC events on newer Windows Server versions.
>
> **SOC NOTE**: Useful on DCs alongside Security events 4768/4769/4771 for Kerberos abuse such as Kerberoasting, AS-REP roasting, RC4/DES downgrade and forged tickets (MITRE ATT&CK T1558). Collect it from every DC during an AD investigation; missing or cleared log files are suspicious (T1070.001).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_


