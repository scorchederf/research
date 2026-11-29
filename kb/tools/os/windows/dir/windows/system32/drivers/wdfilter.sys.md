---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\WdFilter.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - driver
  - defender
aliases:
  - WdFilter.sys
  - WdFilter
  - Microsoft Defender Antivirus Mini-Filter Driver
url:
  - https://learn.microsoft.com/defender-endpoint/defender-antivirus-compatibility-without-mde
  - https://learn.microsoft.com/windows-hardware/drivers/ifs/allocated-altitudes
  - https://learn.microsoft.com/troubleshoot/sql/database-engine/security/antivirus-and-sql-server
  - https://learn.microsoft.com/defender-endpoint/troubleshoot-service-startup-problems
  - https://learn.microsoft.com/defender-endpoint/troubleshoot-onboarding
---

**fullpath**:C:\Windows\System32\drivers\WdFilter.sys

# description

Microsoft Defender Antivirus Mini-Filter Driver (service name WdFilter), a file system minifilter at altitude 328010 in the FSFilter Anti-Virus group. Ships with Microsoft Defender Antivirus alongside WdBoot, WdNisDrv, WdNisSvc and WinDefend; inspect it with fltmc.

## simple description

> ### 2026-11-29 Claude said
> WdFilter.sys is the kernel driver that lets Microsoft Defender Antivirus see file activity in real time. It sits in the file system stack and intercepts file opens, writes and executions so Defender can scan them. It starts at boot and should always be running when Defender is the active antivirus. If it is stopped, real-time protection is effectively blind.
>
> **SOC NOTE**: Attackers try to unload or disable it (fltmc unload WdFilter, changing the WdFilter service Start value, or altitude tampering) to impair defenses (MITRE ATT&CK T1562.001). Watch for changes under HKLM\SYSTEM\CurrentControlSet\Services\WdFilter, fltmc usage, and Defender events 5001/5010. BYOVD tooling also targets it.
>

# purpose

Learn documents WdFilter as the Microsoft Defender Antivirus Mini-Filter Driver: start type Boot (Start = 0), Running when Defender is enabled and Stopped (Demand_start) when Defender is disabled or a non-Microsoft antivirus is installed; in passive mode it is set to manual. Its allocated minifilter altitude is 328010 (Microsoft). fltmc instances shows which volumes it scans. Changing its start value is unsupported and may require reimaging.


