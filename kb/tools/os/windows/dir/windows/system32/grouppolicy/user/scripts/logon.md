---
created: 2026-11-29
fullpath: 'C:\Windows\System32\GroupPolicy\User\Scripts\Logon'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - grouppolicy
aliases:
  - 'Logon'
  - 'Group Policy logon scripts'
url:
  - https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-scripts
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-grouppolicy
  - https://learn.microsoft.com/troubleshoot/windows-client/group-policy/logon-scripts-not-run-for-long-time
---

**fullpath**:C:\Windows\System32\GroupPolicy\User\Scripts\Logon

# description

Location used by Local Group Policy for user logon scripts. Learn documents the Group Policy scripts client-side extension: scripts are processed during policy refresh but individual scripts run only when a user logs on or logs off. Related settings are Run logon scripts synchronously, Configure Logon Script Delay and Specify maximum wait time for Group Policy scripts.

## simple description

> ### 2026-11-29 Claude said
> This folder holds logon scripts assigned through the local Group Policy (gpedit.msc) under User Configuration > Windows Settings > Scripts (Logon/Logoff). Any script placed here and registered in the local policy runs every time a user signs in. It is part of the local GPO stored under C:\Windows\System32\GroupPolicy, alongside a Machine folder for computer settings. Usually it is empty on standalone machines.
>
> **SOC NOTE**: Adversaries abuse logon scripts for persistence (MITRE ATT&CK T1037.001 Logon Script (Windows) and T1547). Look for unexpected .bat/.cmd/.ps1/.vbs files here and a matching scripts.ini/psscripts.ini in the parent Scripts folder; correlate with gpt.ini version changes and process creation from gpscript.exe at logon.
>

# purpose

Learn describes how scripts assigned through Group Policy are processed: the scripts extension is processed during a background refresh, but individual scripts run only when a user logs on and logs off. By default the Group Policy client waits five minutes before running logon scripts (Configure Logon Script Delay, registry value `EnableLogonScriptDelay` under `Software\Policies\Microsoft\Windows\System`). `Run logon scripts synchronously` (`RunLogonScriptSync`) makes File Explorer wait until logon scripts finish, and `Specify maximum wait time for Group Policy scripts` limits total script run time (default 600 seconds).

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_
