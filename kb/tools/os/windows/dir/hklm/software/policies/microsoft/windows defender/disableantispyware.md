---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\DisableAntiSpyware'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - defender
  - policy
aliases:
  - "DisableAntiSpyware"
  - "Turn off Microsoft Defender Antivirus"
  - "DisableAntiSpywareDefender"
url:
  - https://learn.microsoft.com/windows-hardware/customize/desktop/unattend/security-malware-windows-defender-disableantispyware
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-microsoftdefenderantivirus
  - https://learn.microsoft.com/defender-endpoint/troubleshoot-microsoft-defender-antivirus-when-migrating
  - https://learn.microsoft.com/defender-endpoint/troubleshoot-settings
  - https://learn.microsoft.com/defender-endpoint/troubleshoot-onboarding
  - https://learn.microsoft.com/azure/governance/policy/samples/guest-configuration-baseline-windows
---

**fullpath**:HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\DisableAntiSpyware

# description

`DisableAntiSpyware` is a REG_DWORD policy value under `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender` that backs the Group Policy setting **Turn off Microsoft Defender Antivirus** (WindowsDefender.admx, Computer Configuration > Windows Components > Microsoft Defender Antivirus; MDM CSP `ADMX_MicrosoftDefenderAntivirus/DisableAntiSpywareDefender`). It is a legacy setting that Microsoft has removed / ignores on modern platforms and is protected by tamper protection.

## simple description

> ### 2026-11-29 Claude said
> This policy value tells Windows to turn off Microsoft Defender Antivirus. Setting it to 1 used to disable Defender completely; 0 forces Defender on. It was meant for OEMs and admins installing another antivirus, but modern Defender turns itself off automatically when another AV registers, and newer platform versions ignore this value.
>
> **SOC NOTE**: Classic defense-evasion indicator (MITRE ATT&CK T1562.001 Impair Defenses: Disable or Modify Tools): malware and ransomware scripts write `DisableAntiSpyware=1` via `reg add` or PowerShell. Alert on registry writes to this value (Sysmon 13, Defender event 5007 configuration change) and on tamper-protection blocks; on Windows 10 1903+ with tamper protection it usually has no effect but still reveals intent.
>

# purpose

Specifies whether to disable Microsoft Defender Antivirus. If the policy is enabled, Defender doesn't run or scan; if disabled, Defender runs regardless of other installed antivirus; if not configured, Windows manages Defender and turns it off automatically when another AV is installed. Microsoft recommends leaving it unconfigured. It is ignored for Defender for Endpoint-onboarded devices on antimalware platform 4.18.2108.4 and later, discontinued on Windows 10 as of platform 4.18.2007.8, and changes aren't applied when tamper protection is enabled. The Windows security baseline expects the value `0` (Critical). Before 4.18.2108.4, `DisableAntispyware=1` under `HKLM\SOFTWARE\Microsoft\Windows Defender` could also prevent Defender from starting.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `DisableAntiSpyware` | REG_DWORD | `0` (default) turns on / force-enables Microsoft Defender Antivirus; `1` turns it off. Ignored on platform 4.18.2108.4+ for onboarded devices and blocked by tamper protection. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender" /v DisableAntiSpyware` | Show the DisableAntiSpyware policy value. |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender"` | List all Defender policy values in the parent key. |
| `GPresult.exe /h gpresult.html` | Generate a Group Policy report showing whether Turn off Microsoft Defender Antivirus is set and the winning GPO. |
