---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Notification Packages'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - lsa
  - password-filter
aliases:
  - Notification Packages
  - password filter registration
url:
  - https://learn.microsoft.com/windows/win32/secmgmt/installing-and-registering-a-password-filter-dll
  - https://learn.microsoft.com/windows/win32/secmgmt/password-filters
  - https://learn.microsoft.com/windows/win32/secmgmt/password-filter-programming-considerations
  - https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Notification Packages

# description

`Notification Packages` is a REG_MULTI_SZ value under `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` that registers password filter DLLs with the Local Security Authority (LSA). Each entry is a DLL name without the `.dll` extension, with the DLL copied to `\Windows\System32`. Related items are Microsoft's `passfilt.dll` and third-party filters such as MIM's `Pcnsflt.dll`.

## simple description

> ### 2026-11-29 Claude said
> This registry value lists password filter DLLs that Windows loads into LSASS. When anyone changes a password, LSA calls every listed filter: first to check the new password, then to notify it that the change happened. Legitimate products use it for password policy or syncing passwords to other systems. Because the filter sees the new password in plain text, it is very sensitive.
>
> **SOC NOTE**: A classic credential-theft persistence: attackers add a malicious DLL name here so LSASS hands it every new cleartext password (MITRE ATT&CK T1556.002 Modify Authentication Process: Password Filter DLL). Compare entries against the known baseline (often `scecli` plus vendor filters), check matching DLLs in System32 for signature and timestamps, and watch registry change auditing. LSA protection (RunAsPPL) blocks filters not signed by Microsoft.
>

# purpose

Registers password filters with LSA. Password filters enforce password policy and receive change notifications, for example to sync changes to foreign account databases. For domain accounts the DLL must be installed and registered on every domain controller. Do not overwrite existing entries when adding a filter; append the new DLL name. Filter DLLs run in the local system security context, and with added LSA protection enabled a filter must be Microsoft-signed to load.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `Notification Packages` | REG_MULTI_SZ | List of password filter DLL names (without `.dll`) that LSA calls on password changes. Multiple packages are allowed. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v "Notification Packages"` | Show the registered password filter DLLs. |
