---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest\UseLogonCredential'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - credentials
  - lsass
aliases:
  - UseLogonCredential
  - WDigest Authentication
url:
  - https://learn.microsoft.com/azure/governance/policy/samples/guest-configuration-baseline-windows
  - https://learn.microsoft.com/windows/win32/secauthn/microsoft-digest-ssp
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest\UseLogonCredential

# description

Registry setting that controls WDigest authentication, the Microsoft Digest security support provider (SSP) that implements the Digest Access protocol for HTTP and SASL. Microsoft is deprecating Microsoft Digest (wDigest) starting in Windows 11 22H2. Configured by the MS Security Guide Group Policy setting "WDigest Authentication".

## simple description

> ### 2026-11-29 Claude said
> UseLogonCredential is a DWORD under the WDigest key that decides whether LSASS keeps a plaintext copy of users' passwords in memory for WDigest authentication. 1 means enabled (passwords cached in clear text), 0 means disabled. It is off by default on Windows 8.1 / Server 2012 R2 and later. Setting it back to 1 is a classic attacker trick.
>
> **SOC NOTE**: Attackers set this to 1 (T1112 Modify Registry) so Mimikatz `sekurlsa::wdigest` can dump cleartext passwords from LSASS (T1003.001). Alert on any write to this value (Sysmon Event ID 13, Security 4657), especially followed by LSASS access (Sysmon 10). The secure baseline is 0.
>

# purpose

When WDigest authentication is enabled, Lsass.exe retains a copy of the user's plaintext password in memory, where it can be at risk of theft. If not configured, WDigest is disabled in Windows 8.1 and Windows Server 2012 R2 and enabled by default in earlier versions. Microsoft's security baseline (AZ-WIN-73497, CIS 18.3.7) recommends `Disabled` (value 0); see KB2871997.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `UseLogonCredential` | Registry (expected value 0) | Controls whether WDigest stores the user's plaintext password in LSASS memory; baseline expects `0` (Disabled). |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest\UseLogonCredential"` | List the key's values. |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest" /v UseLogonCredential` | Show the UseLogonCredential value under the WDigest key. |
