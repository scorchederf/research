---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - rdp
  - remote-desktop
aliases:
  - fDenyTSConnections
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/rdp-error-general-troubleshooting
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/client-disconnected-group-policy-updates
  - https://learn.microsoft.com/windows-hardware/customize/desktop/unattend/microsoft-windows-terminalservices-localsessionmanager-fdenytsconnections
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/remote-desktop-cannot-connect-remote-computer
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/cannot-connect-to-vdi-remote-computer
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections

# description

`fDenyTSConnections` is a REG_DWORD value under the Terminal Server key that specifies whether Remote Desktop (RDP) connections are allowed. It is also exposed as an unattend setting of the Microsoft-Windows-TerminalServices-LocalSessionManager component. A policy copy under `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services` (Group Policy "Allow users to connect remotely by using Remote Desktop Services") overrides it.

## simple description

> ### 2026-11-29 Claude said
> This value is the on/off switch for Remote Desktop on a Windows machine. 0 means Remote Desktop connections are allowed, 1 means they are blocked. Changing it is what happens behind the scenes when someone ticks "Allow remote connections to this computer". Group Policy can override it.
>
> **SOC NOTE**: Attackers often flip it to 0 (`reg add ... /d 0`) plus enable the "Remote Desktop" firewall group to gain interactive access or move laterally (MITRE ATT&CK T1021.001, T1112 Modify Registry). Alert on changes to this value (Sysmon Event 13, Security 4657) and correlate with Security 4624 logon type 10 and TerminalServices-LocalSessionManager events.
>

# purpose

Controls whether the RDP listener accepts connections. Value 0 = RDP enabled, 1 = RDP disabled (the unattend default is `true`, connections denied). If the value reverts to 1 after change, a GPO is overriding it; if both the policy and default values are configured, both should be 0 to avoid listener issues. During Group Policy refresh the local setting may temporarily apply and disconnect sessions. Enabling RDP also requires enabling the Remote Desktop firewall rule group.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `fDenyTSConnections` | REG_DWORD | 0 = Remote Desktop connections enabled; 1 = no connections allowed. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections` | Show the value (fDenyTSConnections is a value of the Terminal Server key). |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections"` | Query the path as given (succeeds only if a subkey of that name exists). |
| `REG.exe ADD "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0` | Enable Remote Desktop connections. |
| `netsh advfirewall firewall set rule group="remote desktop" new enable=Yes` | Enable the Remote Desktop firewall exceptions. |
| `gpresult /H c:\gpresult.html` | Check whether a GPO is overriding the setting. |
