---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Sysmon64.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - sysinternals
  - sysmon
  - executable
  - logging
aliases:
  - 'Sysmon64.exe'
  - 'Sysmon'
  - 'System Monitor'
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/sysmon
  - https://learn.microsoft.com/sysinternals/downloads/sysmon
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/overview
  - https://learn.microsoft.com/windows/security/operating-system-security/sysmon/how-to-enable-sysmon
---

**fullpath**:C:\Windows\System32\Sysmon64.exe

# description

System Monitor (Sysmon) is a Windows system service and device driver that stays resident across reboots to monitor and log system activity to the Windows event log, including process creation, network connections and changes to file creation time. It ships as a Sysinternals download (`sysmon64` for 64-bit) and, starting February 2026, as a built-in optional feature for Windows 11 (`Enable-WindowsOptionalFeature -Online -FeatureName Sysmon`). Built-in Sysmon doesn't support coexistence with standalone Sysmon.

## simple description

> ### 2026-11-29 Claude said
> Sysmon64.exe is the 64-bit Sysmon program from Microsoft Sysinternals, now also available as a built-in Windows feature. Once installed it runs as a service with a kernel driver and writes very detailed security events (process starts with command lines and hashes, network connections, DLL loads, registry and file changes) to the Microsoft-Windows-Sysmon/Operational log. It does not block anything; it only records. Defenders configure it with an XML rules file.
>
> **SOC NOTE**: One of the richest telemetry sources for detection (event IDs 1 process create, 3 network, 7 image load, 8 CreateRemoteThread, 10 process access, 11 file create, 13 registry set, 22 DNS). Attackers may unload or reconfigure it (MITRE ATT&CK T1562.001/T1562.006): watch for Sysmon event 4 (service state change), 16 (config change), `sysmon -u`, driver unload (fltmc) or renamed DriverName.
>

# purpose

Logs process creation with full command line, records image hashes (SHA1, MD5, SHA256, IMPHASH), includes process and session GUIDs for correlation, logs driver/DLL loads, raw disk reads, optional network connections and file creation time changes, applies include/exclude rule filtering and generates events from early in the boot. Events are stored in `Applications and Services Logs/Microsoft/Windows/Sysmon/Operational`; Sysmon records but doesn't analyze, alert or block.

# typical use cases

| usage | description |
| --- | --- |
| `sysmon64 -accepteula -i` | Install with default settings (SHA1 hashing, no network monitoring). |
| `sysmon64 -accepteula -i c:\windows\config.xml` | Install with a configuration file. |
| `sysmon64 -c` | Dump the current configuration. |
| `sysmon64 -c c:\windows\config.xml` | Reconfigure an active Sysmon with a configuration file. |
| `sysmon64 -c --` | Reset the configuration to default settings. |
| `sysmon64 -s all` | Display all configuration schema versions. |
| `sysmon64 -u` | Uninstall Sysmon. |
| `Get-Service sysmon*` | Check whether a Sysmon service is already installed. |

# options

| option | description |
| --- | --- |
| `-i [<configfile>]` | Installs the service and driver, optionally with a configuration file. |
| `-c [<configfile>]` | Updates the configuration of an installed Sysmon driver, or dumps the current configuration if no other argument is provided. |
| `-m` | Installs the event manifest (done implicitly on service install). |
| `-s [<schemaversion>]` | Prints the configuration schema definition of the specified version; `all` dumps all versions. Default is latest. |
| `-u [force]` | Uninstalls the service and driver; `force` proceeds even when some components aren't installed. |
| `-accepteula` | Automatically accepts the EULA on installation. |
| `-? config` | Displays more information on configuration files. |
