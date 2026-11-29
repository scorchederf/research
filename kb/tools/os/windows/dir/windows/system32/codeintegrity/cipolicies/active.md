---
created: 2026-11-29
fullpath: 'C:\Windows\System32\CodeIntegrity\CiPolicies\Active'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - app-control
  - wdac
  - code-integrity
aliases:
  - Active
  - CiPolicies\Active
  - App Control policy folder
url:
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/design/deploy-multiple-appcontrol-policies
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/operations/known-issues
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/deployment/deploy-appcontrol-policies-with-script
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/operations/inbox-appcontrol-policies
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/deployment/disable-appcontrol-policies
---

**fullpath**:C:\Windows\System32\CodeIntegrity\CiPolicies\Active

# description

Folder on the OS volume that holds active **multiple policy format** App Control for Business (formerly WDAC) policy binaries, named `{PolicyId GUID}.cip`. A matching location exists on the EFI System Partition (`\Microsoft\Boot\CiPolicies\Active`); related tools are the ConfigCI PowerShell module (ConvertFrom-CIPolicy), CiTool, RefreshPolicy.exe and the ApplicationControl CSP.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the compiled application-control (WDAC / App Control for Business) policies that Windows enforces. Each .cip file is one policy, named after its GUID, and decides which drivers, programs and scripts are allowed to run. Windows itself puts some policies here (for example Smart App Control), and admins or Intune add their own. Policies are activated after a reboot or a refresh with CiTool/RefreshPolicy.
>
> **SOC NOTE**: Writable only by admins/SYSTEM, but attackers with admin rights can drop a crafted .cip to block EDR/AV drivers and binaries ("WDAC-based EDR killing", MITRE T1562.001 Impair Defenses) or delete organization policies to remove restrictions. Monitor file creation/deletion here (Sysmon 11/23), CodeIntegrity/Operational events 3099 (policy activated) and 3076/3077 (audit/block), and compare GUIDs against your known/inbox policy list.
>

# purpose

Deploying policies locally: name the binary exactly `{PolicyGUID}.cip` matching the PolicyID in the XML, copy it to this folder, then reboot (or run RefreshPolicy.exe on Windows 10 1903+ / Windows 11 / Server 2022+). Learn warns never to delete all files here or use wildcard deletion, and not to delete Windows-managed policy files; restart after removing policy files. For single policy format, also check `SiPolicy.p7b` under `System32\CodeIntegrity` and the EFI partition. WMI and Group Policy don't support multiple policies.

# common files found

| file | description |
| --- | --- |
| `{PolicyId GUID}.cip` | Multiple policy format App Control policy binary; GUID equals the <PolicyId> in the policy XML. |
| `{0283ac0f-fff1-49ae-ada1-8a933130cad6}.cip` | VerifiedAndReputableDesktop base policy (Smart App Control on). |
| `{1283ac0f-fff1-49ae-ada1-8a933130cad6}.cip` | VerifiedAndReputableDesktopEvaluation base policy (Smart App Control evaluation mode). |
| `{1678656c-05ef-481f-bc5b-ebd8c991502d}.cip` | VerifiedAndReputableDesktopFlightSupplemental (Smart App Control on, Windows Insider). |
| `{2678656c-05ef-481f-bc5b-ebd8c991502d}.cip` | VerifiedAndReputableDesktopEvaluationFlightSupplemental (evaluation mode, Windows Insider). |
| `{0939ED82-BFD5-4D32-B58E-D31D3C49715A}.cip` | VerifiedAndReputableDesktopTestSupplemental (Secure Boot off, TESTSIGNING on). |
| `{1939ED82-BFD5-4D32-B58E-D31D3C49715A}.cip` | VerifiedAndReputableDesktopEvaluationTestSupplemental (evaluation mode, TESTSIGNING on). |
| `{A244370E-44C9-4C06-B551-F6016E563076}.cip` | Multiple policy format policy using the single policy format GUID; may exist in any policy location. |
