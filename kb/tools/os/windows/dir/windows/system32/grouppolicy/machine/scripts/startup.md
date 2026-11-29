---
created: 2026-11-29
fullpath: 'C:\Windows\System32\GroupPolicy\Machine\Scripts\Startup'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - group-policy
  - persistence
aliases:
  - Startup scripts (Local Group Policy)
url:
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-scripts
  - https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing
---

**fullpath**:C:\Windows\System32\GroupPolicy\Machine\Scripts\Startup

# description

Folder in the local Group Policy object that holds computer startup scripts configured under Computer Configuration\Policies\Windows Settings\Scripts (Startup/Shutdown)\Startup. Related policy settings (Scripts.admx) control ordering, visibility, synchronous execution and maximum wait time.

## simple description

> ### 2026-11-29 Claude said
> This folder holds startup scripts set in the computer's local Group Policy (gpedit.msc). Scripts here run as SYSTEM every time the computer boots, before anyone logs on. The list of scripts to run is recorded in a `scripts.ini` / `psscripts.ini` file in the parent Scripts folder. Legitimate use is rare on standalone machines.
>
> **SOC NOTE**: Attackers with admin rights drop scripts here and register them in `scripts.ini` for SYSTEM-level persistence (T1037 Boot or Logon Initialization Scripts, T1484.001 Group Policy Modification). Review contents and timestamps of this folder and `..\scripts.ini`/`psscripts.ini`; script execution is logged in the Group Policy operational log.
>

# purpose

Startup scripts run when the computer starts; script extensions are processed during Group Policy refresh but individual scripts only run at startup and shutdown (and logon/logoff for user scripts). By default each startup script must finish before the next runs, and the combined set of scripts may run up to 600 seconds unless MaxGPOScriptWaitPolicy changes it. Windows PowerShell scripts run after non-PowerShell scripts unless "Run Windows PowerShell scripts first at computer startup, shutdown" is enabled. Instructions are hidden by default unless "Display instructions in startup scripts as they run" is enabled.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
