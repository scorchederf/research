---
created: 2026-11-29
fullpath: 'C:\Windows\SysmonDrv.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - security/sysmon
aliases:
  - SysmonDrv.sys
  - Sysmon driver
  - System Monitor
url:
  - https://learn.microsoft.com/sysinternals/downloads/sysmon
  - https://learn.microsoft.com/windows-server/administration/windows-commands/sysmon
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/sysmon-configuration-files
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/overview
---

**fullpath**:C:\Windows\SysmonDrv.sys

# description

The device driver component of System Monitor (Sysmon), the Sysinternals tool by Mark Russinovich and Thomas Garnier, which is also available as a built-in optional feature on Windows 11 and Windows Server 2025. The driver works with the Sysmon service to log system activity to the `Microsoft-Windows-Sysmon/Operational` event log; it is installed with `sysmon -i` and removed with `sysmon -u`.

## simple description

> ### 2026-11-29 Claude said
> SysmonDrv.sys is the kernel driver that Sysmon installs to watch what happens on a computer: processes starting, network connections, driver and DLL loads, file creation and registry changes. The driver collects these events and the Sysmon service writes them to the Sysmon Operational event log. It is the default driver name; administrators can rename it in the configuration.
>
> **SOC NOTE**: Attackers target Sysmon to blind defenders (T1562.001 Impair Defenses): unloading the minifilter (`fltmc unload SysmonDrv`), deleting the driver/service, or altering the config in the registry. Monitor Sysmon Event ID 4 (service state change) and 16 (config change), System 7045/7036, and gaps in Sysmon telemetry. A renamed driver (DriverName) may hide its presence.
>

# purpose

Sysmon is a Windows system service and device driver that remains resident across reboots to monitor and log activity to the Windows event log. The driver installs as a boot-start driver to capture activity from early in the boot, which the service writes to the event log when it starts. The `DriverName` configuration entry specifies the name used for the Sysmon driver and service images.


