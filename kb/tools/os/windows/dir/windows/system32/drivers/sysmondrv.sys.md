---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\SysmonDrv.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - driver
  - sysmon
  - sysinternals
aliases:
  - SysmonDrv.sys
  - Sysmon driver
  - System Monitor
url:
  - https://learn.microsoft.com/sysinternals/downloads/sysmon
  - https://learn.microsoft.com/windows-server/administration/windows-commands/sysmon
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/overview
---

**fullpath**:C:\Windows\System32\drivers\SysmonDrv.sys

# description

`SysmonDrv.sys` is the device driver component of System Monitor (Sysmon), which is a Windows system service plus device driver that logs system activity to the Windows event log. Sysmon ships as a Sysinternals download and, from February 2026, as a built-in optional feature of Windows 11 and Windows Server 2025. The driver name can be changed with the `DriverName` configuration entry.

## simple description

> ### 2026-11-29 Claude said
> SysmonDrv.sys is the kernel driver used by Microsoft Sysmon, a free monitoring tool many security teams deploy. The driver watches process creation, network connections, driver and image loads, file changes and more, and hands the data to the Sysmon service, which writes events to the Sysmon/Operational log. Its default name is SysmonDrv, but administrators can rename it. Its presence means the host has rich telemetry available for investigation.
>
> **SOC NOTE**: Attackers enumerate and try to disable or unload it (e.g. `fltmc unload SysmonDrv`, deleting its service key, or blinding its altitude) to evade logging (MITRE ATT&CK T1562.001, T1518.001). Watch for Sysmon EID 4 (service state changed), EID 16 (config change), gaps in Sysmon/Operational events, and System log service stop events.
>

# purpose

The driver installs as a boot-start driver to capture activity from early in the boot, which the service writes to the event log when it starts. Events go to `Applications and Services Logs/Microsoft/Windows/Sysmon/Operational`. It supports logging process creation with full command lines and hashes, driver/DLL loads with signatures, raw disk reads, optional network connections, file creation time changes, and dynamic rule filtering. Install with `sysmon -i [<configfile>]`, update with `sysmon -c`, uninstall with `sysmon -u [force]`.


