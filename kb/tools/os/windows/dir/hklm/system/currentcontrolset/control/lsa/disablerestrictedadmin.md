---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa\DisableRestrictedAdmin'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - rdp
  - lsa
aliases:
  - DisableRestrictedAdmin
url:
  - https://learn.microsoft.com/windows/security/identity-protection/remote-credential-guard
  - https://learn.microsoft.com/security-updates/securityadvisories/2016/2871997
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-credssp
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\Lsa\DisableRestrictedAdmin

# description

REG_DWORD value under the LSA key that enables or disables Restricted Admin mode for Remote Desktop on the remote host. Introduced in Windows 8.1 / Server 2012 R2 and backported by Security Advisory 2871997. Related to Remote Credential Guard, the companion value DisableRestrictedAdminOutboundCreds and the "Restrict delegation of credentials to remote servers" policy.

## simple description

> ### 2026-11-29 Claude said
> This registry value controls whether a computer accepts Remote Desktop connections in Restricted Admin mode. In that mode the RDP client logs on without sending reusable credentials to the server, so a compromised server cannot steal the admin's password. Setting it to 0 allows Restricted Admin (and Remote Credential Guard); 1 or absent means it is not allowed.
>
> **SOC NOTE**: Attackers set this to 0 to enable pass-the-hash over RDP (`mstsc /restrictedadmin` with an NTLM hash, e.g. via Mimikatz), enabling lateral movement without a plaintext password (T1021.001, T1550.002, T1112). Alert on changes to this value (Sysmon 13 / Security 4657) and on RDP logon type 10 with Restricted Admin flagged in event 4624.
>

# purpose

Per Learn, the DisableRestrictedAdmin setting enables or disables Restricted Admin mode; when enabled, DisableRestrictedAdminOutboundCreds controls whether a user connected in Restricted Admin mode can automatically authenticate to remote resources with the machine account. Restricted Admin mode logs on to the remote host without transmitting credentials, and the connection succeeds only if the account has administrator rights on the host. Remote Credential Guard requires this value set to 0 on remote hosts to allow delegation of nonexportable credentials.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |
| backing file | System, System.alt, System.log, System.sav (in %SystemRoot%\System32\Config) |

# values

| value name | type | description |
| --- | --- | --- |
| `DisableRestrictedAdmin` | REG_DWORD | Enables or disables Restricted Admin mode; `0` enables it on remote hosts, as required for Remote Credential Guard and Restricted Admin. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa\DisableRestrictedAdmin"` | List the key's values. |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v DisableRestrictedAdmin` | Show the DisableRestrictedAdmin value under the Lsa key. |
| `reg.exe add HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v DisableRestrictedAdmin /d 0 /t REG_DWORD` | Allow Restricted Admin / Remote Credential Guard on the remote host (from an elevated prompt). |
