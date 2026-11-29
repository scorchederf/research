---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Security Packages'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - lsa
  - persistence
aliases:
  - 'Security Packages'
url:
  - https://learn.microsoft.com/windows/win32/secauthn/registering-ssp-ap-dlls
  - https://learn.microsoft.com/windows/win32/secauthn/restrictions-around-registering-and-installing-a-security-package
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Security Packages

# description

`Security Packages` is a REG_MULTI_SZ value under the LSA key that lists security support provider / authentication package (SSP/AP) DLLs which the LSA loads at every system start. Starting in Windows 8.1, Windows designated this setting for custom third-party SSPs/APs, while the inbox packages are in `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\OSConfig\Security Packages`, which isn't supported for editing.

## simple description

> ### 2026-11-29 Claude said
> Security Packages is a registry value (a list) that tells the Local Security Authority (lsass.exe) which extra authentication DLLs to load when Windows starts. Legitimate entries add support for extra login or security protocols. Each entry is a DLL name without `.dll`, normally located in System32. Anything listed here runs inside lsass.exe with SYSTEM privileges.
>
> **SOC NOTE**: Abused for persistence and credential theft (MITRE ATT&CK T1547.005 Security Support Provider), e.g. Mimikatz `mimilib` to log plaintext passwords. Alert on changes to this value and to `OSConfig\Security Packages`, unsigned DLLs loaded by lsass (Sysmon 7, CodeIntegrity 3033/3063 with RunAsPPL), and new DLLs in System32.
>

# purpose

Each time the system starts, the LSA loads the SSP/AP DLLs in this list and performs the LSA-mode initialization sequence. Security packages implement new security protocols: an SSP provides authenticated connection, message integrity and message encryption services; an AP adds new authentication logic to decide whether a user may sign in. Windows doesn't support removing, replacing or wrapping inbox packages such as Kerberos or NTLM.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `Security Packages` | REG_MULTI_SZ | Names of SSP/AP DLLs without the `.dll` extension; include the full path only if the DLL isn't in %systemroot%\system32. |
| `Default TLS SSP` | REG_SZ | Sibling value: package name (not DLL name) of a custom SSP registered as the default TLS SSP. |

# subkeys

| subkey | description |
| --- | --- |
| `OSConfig` | Holds the inbox `Security Packages` setting; editing it isn't supported and is restricted since Windows 8.1. |

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v "Security Packages"` | List the registered custom SSP/AP DLLs. |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa\OSConfig" /v "Security Packages"` | List the inbox security packages. |
