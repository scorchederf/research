---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-AppLocker%4Packaged app-Execution.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - applocker
aliases:
  - Microsoft-Windows-AppLocker%4Packaged app-Execution.evtx
  - AppLocker Packaged app-Execution log
  - Microsoft-Windows-AppLocker/Packaged app-Execution
url:
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/applocker/using-event-viewer-with-applocker
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/applocker/plan-for-applocker-policy-management
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/applocker/monitor-application-usage-with-applocker
  - https://learn.microsoft.com/troubleshoot/windows-client/shell-experience/modern-inbox-store-apps-troubleshooting-guidance
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-AppLocker%4Packaged app-Execution.evtx

# description

Event log file for the AppLocker Packaged app-Execution channel (Applications and Services Logs\Microsoft\Windows\AppLocker). AppLocker is part of Windows application control; this log covers Universal Windows (packaged .appx) apps affected by the packaged app rule collection. Related logs: EXE and DLL, MSI and Script, Packaged app-Deployment.

## simple description

> ### 2026-11-29 Claude said
> This is the event log where AppLocker records decisions about running packaged (Microsoft Store / UWP / MSIX) apps. Each time a packaged app starts and AppLocker policy applies, an event says whether it was allowed, would have been blocked (audit), or was blocked. Events include the package, user and the rule involved. It is only populated when AppLocker packaged app rules are configured.
>
> **SOC NOTE**: Event 8022 (blocked) and 8021 (audit would block) show attempted execution of disallowed packaged apps; 8020 shows allowed runs, giving an execution history of packaged apps per user. Useful for detecting policy bypass attempts and for application inventory (MITRE ATT&CK defense: T1204 user execution context). Logs are verbose; forward selectively.
>

# purpose

Learn documents that AppLocker creates an event each time a process tries to run, including file/package, user and rule GUID. The Packaged app-Execution log contains events for Universal Windows apps affected by the packaged app rule collection. Relevant event IDs: 8020 (allowed to run), 8021 (allowed but would have been prevented if enforced), 8022 (prevented from running), 8027 (no packaged apps can run while Exe rules are enforced and no Packaged app rules exist). Blocked inbox apps (for example 8022 for MICROSOFT.WINDOWS.SEARCH) can break Windows features.


