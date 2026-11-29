---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer\DllName'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - w32time
  - persistence
aliases:
  - DllName
  - NtpServer
url:
  - https://learn.microsoft.com/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings
  - https://learn.microsoft.com/windows/win32/sysinfo/registering-a-time-provider
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer\DllName

# description

The `DllName` value of the Windows Time service NtpServer time provider, giving the DLL that implements the provider. It belongs to the W32Time service; related values are `Enabled` and `InputProvider`.

## simple description

> ### 2026-11-29 Claude said
> The Windows Time service (W32Time) loads time providers listed under its TimeProviders key, and DllName points to the DLL for each one. For NtpServer, the default is the built-in `W32Time.dll` in System32. The service runs inside svchost as LOCAL SERVICE and loads the DLL when the provider starts. Changing it makes the time service load a different DLL.
>
> **SOC NOTE**: Time provider DLLs are a known persistence mechanism (MITRE ATT&CK T1547.003 Time Providers): an attacker with admin rights replaces DllName or adds a provider key so their DLL loads at boot. Any value other than `%windir%\System32\W32Time.dll` is suspicious; check Sysmon registry events (13) and image loads into the W32Time svchost.
>

# purpose

The system loads each time provider from its key under `HKLM\System\CurrentControlSet\Services\W32Time\TimeProviders\<ProviderName>`. `DllName` is the name of the DLL that contains the provider (REG_SZ). The time provider manager enumerates the TimeProviders keys and starts each enabled provider at system startup and whenever parameters change.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `DllName` | REG_SZ | Location of the DLL for the time provider. Default on domain members and stand-alone clients and servers is `%windir%\System32\W32Time.dll`. |
| `Enabled` | REG_DWORD | Whether the NtpServer provider is enabled (1 = yes, 0 = no); default 0. |
| `InputProvider` | REG_DWORD | Whether the provider is an input provider (1) or output provider; default 0 for NtpServer. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer\DllName"` | List the key's values. |
