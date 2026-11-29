---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\WMI\LwtNetLog.etl'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - etw
aliases:
  - LwtNetLog.etl
url:
---

**fullpath**:C:\Windows\System32\LogFiles\WMI\LwtNetLog.etl

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> LwtNetLog.etl is an Event Trace Log file written by a built-in ETW AutoLogger session ("LwtNetLog") that records low-level networking events, mainly for wireless (WLAN), NDIS and connectivity components, starting at boot. It is a binary trace, read with tools like Event Viewer, tracerpt or netsh trace convert. It is overwritten in a circular way and mostly used by Microsoft and admins for network troubleshooting.
>
> **SOC NOTE**: Can reveal Wi-Fi networks (SSIDs) the host connected to and connection timing, useful for timelines and location context. Tampering with or disabling the AutoLogger under `HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger` is a defense evasion technique (MITRE ATT&CK T1562.006 Indicator Blocking).
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
