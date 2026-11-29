---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Sysmon.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - sysmon
  - telemetry
aliases:
  - Sysmon.exe
  - System Monitor
  - Sysmon
  - built-in Sysmon
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/sysmon
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/overview
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/how-to-enable-sysmon
  - https://learn.microsoft.com/sysinternals/downloads/sysmon
---

**fullpath**:C:\Windows\System32\Sysmon.exe

# description

System Monitor (Sysmon) is a Windows system service and device driver that stays resident across reboots to monitor and log system activity (process creation, network connections, file creation time changes and more) to the Windows event log. Starting February 2026 it is a built-in optional feature of Windows 11 (feature name `Sysmon`), disabled by default; the standalone version ships in Sysinternals and the two cannot coexist.

## simple description

> ### 2026-11-29 Claude said
> Sysmon is a free Microsoft monitoring tool that records detailed security events, like every program that starts (with its command line and hash), network connections, and file and registry changes. It writes them to the Microsoft-Windows-Sysmon/Operational event log. What it logs is controlled by an XML configuration file. It does not block anything; it only records.
>
> **SOC NOTE**: One of the most valuable endpoint telemetry sources (Event ID 1 process create, 3 network connect, 7 image load, 8 CreateRemoteThread, 10 ProcessAccess for LSASS dumping, 11 FileCreate, 12-14 registry, 22 DNS, 23/26 file delete, 25 process tampering). Attackers try to blind it (T1562.001 / T1562.002): `sysmon -u`, unloading the SysmonDrv driver with fltmc, replacing the config with `sysmon -c`, or clearing the log; alert on Sysmon Event ID 4 (service state change) and 16 (config change) and on gaps in the log. Check the config (`sysmon -c`) to know what coverage exists.
>

# purpose

Sysmon installs a service and a boot-start driver so activity from early boot is captured and written once the service starts. Events go to Applications and Services Logs/Microsoft/Windows/Sysmon/Operational. Install, uninstall and configuration changes do not require a reboot. Sysmon records activity only; it does not analyze events, generate alerts or block activity, so events should be forwarded to Windows Event Collection or a SIEM. Built-in Sysmon event messages are localized, while the XML event data stays the same across languages. Built-in Sysmon is enabled with `Enable-WindowsOptionalFeature -Online -FeatureName Sysmon`, after checking that no standalone Sysmon service exists.

# typical use cases

| usage | description |
| --- | --- |
| `Get-Service sysmon*` | Check whether a (standalone) Sysmon service is already installed. |
| `Enable-WindowsOptionalFeature -Online -FeatureName Sysmon` | Install the built-in Sysmon optional feature. |
| `sysmon -accepteula -i` | Install with default settings. |
| `sysmon -accepteula -i c:\windows\config.xml` | Install with a configuration file. |
| `sysmon -c` | Dump the current configuration. |
| `sysmon -c c:\windows\config.xml` | Reconfigure Sysmon with a configuration file. |
| `sysmon -c --` | Reset the configuration to default settings. |
| `sysmon -s` | Display the configuration schema. |
| `sysmon -s all` | Display all configuration schema versions. |
| `sysmon -u` | Uninstall Sysmon. |

# options

| option | description |
| --- | --- |
| `-i [<configfile>]` | Installs the service and driver, optionally with a configuration file. |
| `-c [<configfile>]` | Updates the configuration of an installed Sysmon driver, or dumps the current configuration if no argument is given. |
| `-m` | Installs the event manifest (also done implicitly on service install). |
| `-s [<schemaversion>]` | Prints the configuration schema of the specified version; `all` dumps all versions; default is latest. |
| `-u [force]` | Uninstalls the service and driver; `force` proceeds even when some components aren't installed. |
| `-accepteula` | Automatically accepts the EULA on installation. |
| `-? config` | Displays more information on configuration files. |
