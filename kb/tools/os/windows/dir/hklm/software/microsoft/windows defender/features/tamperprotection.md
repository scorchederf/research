---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows Defender\Features\TamperProtection'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - defender
  - tamper-protection
aliases:
  - 'TamperProtection'
  - 'Tamper protection'
url:
  - https://learn.microsoft.com/defender-endpoint/tamper-protection-overview
  - https://learn.microsoft.com/defender-endpoint/tamper-protection-antivirus-exclusions
  - https://learn.microsoft.com/windows/client-management/mdm/defender-csp
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows Defender\Features\TamperProtection

# description

Tamper protection is a Microsoft Defender Antivirus / Microsoft Defender for Endpoint feature that protects security settings such as real-time protection, behavior monitoring, cloud protection and exclusions from unwanted changes. On Windows it can be configured through the Microsoft Defender portal, Intune (Defender CSP `Configuration/TamperProtection`) or the Windows Security app. Learn documents the related `HKLM\SOFTWARE\Microsoft\Windows Defender\Features` key (for example the `TPExclusions` value) for viewing state only.

## simple description

> ### 2026-11-29 Claude said
> `TamperProtection` is a value under the Defender Features key that records whether Microsoft Defender's tamper protection is turned on. Tamper protection stops people and programs, even local admins, from switching off real-time protection or other Defender settings. Common data values are 5 (on) and 4 (off), though it is meant to be read, not edited; changes must come from the Windows Security app, Intune or the Defender portal.
>
> **SOC NOTE**: Attackers try to impair defenses (MITRE ATT&CK T1562.001) by disabling Defender; a value showing tamper protection off on a managed device is a red flag. Watch Defender Operational events 5007 (configuration changed) and 5013 (tamper protection blocked a change), and registry change telemetry (Sysmon 13) on this key.
>

# purpose

On Windows devices, tamper protection keeps virus and threat protection, real-time protection, behavior monitoring, IOAV, cloud protection, security intelligence updates, automatic actions, notifications and archive scanning enabled, blocks changes to exclusions and blocks attempts to modify Defender Antivirus settings through the registry. Changes made through management tools, including Group Policy, might appear to succeed but are blocked. Learn warns not to change the values under `HKLM\SOFTWARE\Microsoft\Windows Defender\Features`; use them to view state only.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `TPExclusions` | | Sibling value in the `Features` key: `1` = requirements met and exclusions are tamper protected; `0` = tamper protection isn't protecting exclusions. |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows Defender\Features\TamperProtection"` | List the key's values. |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows Defender\Features" /v TPExclusions` | Check whether exclusions are tamper protected. |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows Defender" /v ManagedDefenderProductType` | Check whether the device is managed only by Intune (`6`) or Configuration Manager (`7`). |
