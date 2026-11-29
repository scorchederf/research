---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-AppXDeploymentServer%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - appx
  - msix
aliases:
  - Microsoft-Windows-AppXDeploymentServer%4Operational.evtx
  - Microsoft-Windows-AppXDeploymentServer/Operational
  - AppXDeployment-Server
url:
  - https://learn.microsoft.com/windows/win32/appxpkg/troubleshooting
  - https://learn.microsoft.com/windows/win32/appxpkg/how-to-troubleshoot-app-package-signature-errors
  - https://learn.microsoft.com/windows/configuration/policy-based-inbox-app-removal/policy-based-inbox-app-removal
  - https://learn.microsoft.com/windows/msix/desktop/managing-your-msix-deployment-troubleshooting
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-AppXDeploymentServer%4Operational.evtx

# description

Event log file for the Microsoft-Windows-AppXDeploymentServer/Operational channel (Event Viewer: Applications and Services Logs > Microsoft > Windows > AppXDeployment-Server). It records deployment, registration and removal of Windows app packages (.msix/.appx) and is the first log Microsoft recommends checking for packaging and deployment failures. Related: AppxPackagingOM log and the `Get-AppxLog` cmdlet.

## simple description

> ### 2026-11-29 Claude said
> Every time a Store app, MSIX or AppX package is installed, updated, registered for a user or removed, the AppX Deployment Service writes events here. Errors include an error code and a description of what failed. It is the main place to look when a modern app will not install or a built-in app disappears.
>
> **SOC NOTE**: Records package names, publishers and source paths/URIs of installed packages, which reveals malicious MSIX/AppInstaller sideloading (T1204.002, ms-appinstaller abuse) and persistence via app packages. Look for installs from unusual locations or unsigned/dev-mode packages and correlate with StateRepository-Machine.srd.

# purpose

Provides detailed diagnostics for app package deployment operations. Learn documents these event IDs:

| event ID | description |
| --- | --- |
| 404 | Deployment error; gives the error code and the reason the deployment failed. |
| 465 | Problem opening the package (often precedes 404); see AppxPackagingOM log. |
| 606 | Package removed by the in-box app removal policy at first user logon after OOBE. |
| 614 | Removal policy failed to remove a package at first user logon after OOBE. |
| 762 | Install blocked because a removal policy is in place for the package. |
| 873 | PFN in the dynamic removal list is a system component and was not removed. |
| 874 | PFN is part of a non-removable AI component. |
| 875 | PFN in the dynamic removal list is malformed; no removal action taken. |

`Get-AppxLog` in PowerShell displays the events for the most recent deployment operation.
