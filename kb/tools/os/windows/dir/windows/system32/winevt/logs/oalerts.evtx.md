---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\OAlerts.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - eventlog
  - office
aliases:
  - OAlerts.evtx
  - Microsoft Office Alerts
url:
  - https://learn.microsoft.com/office/client-developer/shared/troubleshooting-office-files-and-custom-solutions-with-the-telemetry-log
---

**fullpath**:C:\Windows\System32\winevt\Logs\OAlerts.evtx

# description

OAlerts.evtx is the file behind the Microsoft Office Alerts event log, viewable in Windows Event Viewer. Learn's Office Telemetry Log documentation points to this log for more details on Office Add-in runtime and licensing errors.

## simple description

> ### 2026-11-29 Claude said
> OAlerts.evtx stores the "Microsoft Office Alerts" event log. Office applications (Word, Excel, Outlook, etc.) write an event each time they show the user an alert dialog, such as "Do you want to save changes?", file-in-use or macro/security warnings. Events (mostly ID 300) include the app name and the dialog text.
>
> **SOC NOTE**: Useful for reconstructing user activity: it can show document names a user opened or saved, and security prompts (for example Protected View or macro warnings) shown around phishing execution (MITRE ATT&CK T1204.002). Events persist after documents are deleted, making it a good timeline source.
>

# purpose

Per Learn, the Microsoft Office Alerts log contains more details when an Office Add-in encounters a runtime error (telemetry event 19) or fails to verify licensing (event 20); view it with the Windows Event Viewer on the computer that encountered the error.
