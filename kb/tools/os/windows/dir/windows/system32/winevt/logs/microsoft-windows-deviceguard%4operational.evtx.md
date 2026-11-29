---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-DeviceGuard%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - event-log
  - device-guard
  - vbs
aliases:
  - Microsoft-Windows-DeviceGuard%4Operational.evtx
  - Microsoft-Windows-DeviceGuard/Operational
url:
  []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-DeviceGuard%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> This file is the event log for the Device Guard component, stored in the standard Windows event log folder. It records events about virtualization-based security (VBS), such as whether VBS and its protections were configured and started at boot. You can read it in Event Viewer under Applications and Services Logs > Microsoft > Windows > DeviceGuard > Operational. It is mainly useful for checking that VBS-based protections are actually running.
>
> **SOC NOTE**: Use it to confirm whether VBS/HVCI/Credential Guard were active at a given time; failures or a disabled state can indicate defense evasion (MITRE ATT&CK T1562.001) such as tampering with DeviceGuard registry policy. Correlate with CodeIntegrity/Operational and System log WinInit events 13-17 for Credential Guard. Clearing of this log is itself an indicator (T1070.001).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_


