---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa\RunAsPPL'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/registry
  - security/credential-protection
aliases:
  - RunAsPPL
  - LSA protection
  - Configures LSASS to run as a protected process
url:
  - https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-lsa
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\Lsa\RunAsPPL

# description

`RunAsPPL` is a value under the `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` key that enables added LSA protection, making the LSASS process run as a protected process light (PPL). It is part of Windows credential protection on Windows 8.1 / Windows Server 2012 R2 and later, and can also be set by the `ConfigureLsaProtectedProcess` policy (Group Policy or Intune Policy CSP).

## simple description

> ### 2026-11-29 Claude said
> RunAsPPL tells Windows to run lsass.exe, the process that holds logon credentials, as a protected process. When enabled, normal processes, even administrators, cannot read LSASS memory or inject code into it unless they are signed and protected themselves. A value of 1 also locks the setting in UEFI firmware so it cannot simply be switched off in the registry.
>
> **SOC NOTE**: Key defence against credential dumping (T1003.001 LSASS Memory, e.g. Mimikatz). Watch for changes to this value (set to 0 or deleted) as defence evasion (T1112, T1562), and for vulnerable/signed driver loads used to strip PPL. Code Integrity Operational events 3033/3063 (and audit 3065/3066) show plug-ins or drivers LSASS refused to load.
>

# purpose

Configures added protection for the Local Security Authority (LSA) to prevent nonprotected processes from reading LSASS memory and injecting code. When enabled with UEFI lock and Secure Boot, the setting is stored in a UEFI variable and changing the registry has no effect. Changes take effect after a restart. On new installations of Windows 11 22H2+ that are enterprise joined and HVCI capable, LSA protection is enabled by default without UEFI lock.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `RunAsPPL` | REG_DWORD | `0` (or value deleted) disables LSA protection; `1` enables it with a UEFI variable (UEFI lock); `2` enables it without a UEFI variable (enforced only on Windows 11 22H2 and later). Restart required. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v RunAsPPL` | Show the RunAsPPL value (RunAsPPL is a value under the Lsa key). |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa"` | List all values of the Lsa key, including RunAsPPL. |

