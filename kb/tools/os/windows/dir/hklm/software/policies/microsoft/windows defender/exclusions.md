---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - defender
  - group-policy
aliases:
  - Exclusions
  - Microsoft Defender Antivirus Exclusions policy
url:
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-microsoftdefenderantivirus
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-defender
  - https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-exclusions-configure
  - https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-exclusions-overview
  - https://learn.microsoft.com/defender-endpoint/switch-to-mde-phase-2
---

**fullpath**:HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions

# description

This key holds the Group Policy (WindowsDefender.admx) settings under **Computer Configuration > Administrative Templates > Windows Components > Microsoft Defender Antivirus > Exclusions**. It stores path, extension and process exclusions plus the switch for server automatic exclusions. The same settings can be set via the Defender Policy CSP, `Set-MpPreference`/`Add-MpPreference` and Configuration Manager.

## simple description

> ### 2026-11-29 Claude said
> This registry key stores the list of files, folders, file extensions and processes that Microsoft Defender Antivirus is told by policy NOT to scan. It is normally written by Group Policy or MDM. Each exclusion is stored as a value name (the path, extension or process) with data `0`. Anything listed here is a blind spot for antivirus.
>
> **SOC NOTE**: Attackers with admin rights add exclusions here (or with `Add-MpPreference`) so their tools are not scanned (MITRE ATT&CK T1562.001 Impair Defenses: Disable or Modify Tools). Check the `Paths`, `Extensions` and `Processes` subkeys for temp folders, user profiles, `.exe`/`.ps1` or LOLBins. Defender logs config changes as event 5007 in Microsoft-Windows-Windows Defender/Operational; tamper protection can block exclusion changes in some conditions.
>

# purpose

Applies policy-managed custom exclusions for Microsoft Defender Antivirus. Every exclusion is a protection gap, so Microsoft recommends using them sparingly. Exclusions set in Group Policy appear in the Windows Security app. Microsoft's migration guidance shows exporting this key and importing it with `regedit.exe /s` to deploy exclusions.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

| value name | type | description |
| --- | --- | --- |
| `Exclusions_Paths` | _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_ | Enables the **Path Exclusions** policy (file and folder exclusions for scheduled and real-time scans). |
| `Exclusions_Extensions` | _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_ | Enables the **Extension Exclusions** policy (file types excluded from scheduled, custom and real-time scans). |
| `Exclusions_Processes` | _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_ | Enables the **Process Exclusions** policy (files opened by the listed processes are not scanned in real time). |
| `DisableAutoExclusions` | _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_ | **Turn off Auto Exclusions**: when enabled, Defender does not apply the predefined server automatic exclusions. |

# subkeys

| subkey | description |
| --- | --- |
| `Paths` | One value per excluded file or folder path (value name = path, data `0`). Wildcards and system environment variables are supported. |
| `Extensions` | One value per excluded file extension (value name = extension, data `0`). |
| `Processes` | One value per process whose opened files are excluded (value name = process path, data `0`). |

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions"` | List the key's values. |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions" /s` | List the key and all exclusion subkeys (Paths, Extensions, Processes). |
| `reg export "HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Exclusions" C:\temp\MDAV_Exclusion.reg` | Export the exclusions key to a .reg file. |
| `regedit.exe /s c:\temp\MDAV_Exclusion.reg` | Silently import an exported exclusion key (Microsoft migration guidance). |
