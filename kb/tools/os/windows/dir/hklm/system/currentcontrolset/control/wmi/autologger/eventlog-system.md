---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\EventLog-System'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/registry
  - logging/etw
aliases:
  - EventLog-System
  - AutoLogger
url:
  - https://learn.microsoft.com/windows/win32/etw/configuring-and-starting-an-autologger-session
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\EventLog-System

# description

An AutoLogger session key under `HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger`. Event Tracing for Windows (ETW) uses each subkey of `Autologger` to configure a trace session that starts early in boot, with one subkey per enabled provider GUID. The specific `EventLog-System` session is not described on Learn; the generic AutoLogger structure below applies.

## simple description

> ### 2026-11-29 Claude said
> EventLog-System is the boot-time ETW session that feeds events into the Windows System event log. Its registry key lists which providers (by GUID) send events to the System log and whether each is enabled. Because it starts before user logon, it captures early-boot events from drivers and services.
>
> **SOC NOTE**: Attackers can disable or remove provider subkeys (setting `Enabled` to 0 or the session `Start` to 0) to blind System event logging (T1562.002 Disable Windows Event Logging, T1562.006 Indicator Blocking). Baseline this key and alert on modifications; similar tampering targets EventLog-Security/Application and Defender sessions.
>

# purpose

AutoLogger sessions record events that occur early in the operating system boot process, before the user logs in. Each AutoLogger session is configured as a key under `Autologger`; the `Start` and `Guid` values are the only ones required, and other values use defaults. Each provider enabled to the session is a subkey named after the provider's GUID.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `BufferSize` | REG_DWORD | Size of each buffer in kilobytes; should be less than one megabyte. |
| `ClockType` | REG_DWORD | Timer for event timestamps: 1 performance counter (default on Vista+), 2 system timer, 3 CPU cycle counter. |
| `DisableRealtimePersistence` | REG_DWORD | Set to 1 to disable real-time persistence; default 0 (enabled) for real-time sessions. |
| `FileCounter` | REG_DWORD | Do not set; serial number used to increment the log file name when `FileMax` is specified. |
| `FileName` | REG_SZ | Fully qualified log file path; defaults to `%SystemRoot%\System32\LogFiles\WMI\<sessionname>.etl`. |
| `FileMax` | REG_DWORD | Maximum number of log file instances ETW creates (up to 16). |
| `MaxFileSize` | REG_DWORD | Maximum log file size in MB; 0 means no limit, default 100 MB. |
| `MaximumBuffers` | REG_DWORD | Maximum number of buffers to allocate. |
| `MinimumBuffers` | REG_DWORD | Minimum number of buffers allocated at startup (at least two per processor). |
| `Start` | REG_DWORD | 1 starts the AutoLogger session at next restart; 0 does not. |
| `Status` | REG_DWORD | Startup status; Win32 error code on failure, 0 (ERROR_SUCCESS) on success. |
| `Boot` | REG_DWORD | Debugging only: 1 starts the session earlier in kernel initialization (Windows Server 2022+), hurting boot time. |

# subkeys

| subkey | description |
| --- | --- |
| `{ProviderGuid}` | One subkey per provider enabled to the session, named with the provider's GUID. |

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\EventLog-System"` | List the key's values. |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\EventLog-System" /s` | List the session values and all provider subkeys recursively. |

