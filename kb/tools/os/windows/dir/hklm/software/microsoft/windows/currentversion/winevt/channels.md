---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Channels'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - eventlog
aliases:
  - WINEVT\Channels
url:
  - https://learn.microsoft.com/windows/win32/wes/getting-and-setting-a-channel-s-configuration-properties
  - https://learn.microsoft.com/windows/win32/wes/defining-channels
  - https://learn.microsoft.com/windows/win32/api/winevt/ne-winevt-evt_channel_config_property_id
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Channels

# description

Registry location related to Windows Event Log channels. Learn documents channels as sinks that collect events, defined in provider manifests as Admin, Operational, Analytic or Debug, and configured at run time through the Windows Event Log API (EvtOpenChannelConfig, EvtSetChannelConfigProperty, EvtSaveChannelConfig) or wevtutil. Learn does not document this specific registry key.

## simple description

> ### 2026-11-29 Claude said
> This key holds one subkey per registered event log channel (for example `Microsoft-Windows-PowerShell/Operational`). Each subkey stores the channel's configuration, such as whether it is enabled, its type, log file path, maximum size, retention and access permissions (`ChannelAccess` SDDL). Event Viewer and wevtutil changes to a channel end up here. It is part of the SOFTWARE hive.
>
> **SOC NOTE**: Attackers set `Enabled` to 0 on key channels (Sysmon, PowerShell, TaskScheduler, Defender) or tamper with `ChannelAccess` to blind logging (T1562.002 Disable Windows Event Logging). Monitor registry writes under this key (Sysmon 13, Security 4657) and baseline Enabled values for critical channels.
>

# purpose

Per Learn, a channel is initially configured in the provider manifest and many of its properties can be changed at run time by administrators running elevated; configurable properties include access, retention, autoBackup, maxSize, log file path, level and keywords (EVT_CHANNEL_CONFIG_PROPERTY_ID). Learn does not state that these properties are stored in this key.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |
| backing file | Software, Software.log, Software.sav (in %SystemRoot%\System32\Config) |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WINEVT\Channels"` | List the key's values. |
