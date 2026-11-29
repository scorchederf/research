---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-LSA%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - eventlog
  - lsa
aliases:
  - Microsoft-Windows-LSA%4Operational.evtx
  - Microsoft-Windows-LSA/Operational
url:
  - https://learn.microsoft.com/windows/win32/eventlog/eventlog-key
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-eventlog
  - https://learn.microsoft.com/azure/azure-local/manage/manage-syslog-forwarding
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-LSA%4Operational.evtx

# description

Event log file backing the `Microsoft-Windows-LSA/Operational` channel of the Local Security Authority. Event log files are stored by default in `%SystemRoot%\System32\winevt\Logs`, with a file name based on the channel name; the location can be changed with wevtutil.exe or Group Policy. Microsoft's Azure Local syslog forwarding reference queries this channel for event ID 300 (groups assigned to a new logon).

## simple description

> ### 2026-11-29 Claude said
> This file is the Windows event log for the LSA (Local Security Authority) Operational channel. LSA (lsass.exe) handles sign-ins, tokens and security policy, and this channel records extra operational detail about that work. The `%4` in the file name stands for the `/` in the channel name `Microsoft-Windows-LSA/Operational`. You open it with Event Viewer under Applications and Services Logs > Microsoft > Windows > LSA, or with `wevtutil` / `Get-WinEvent`.
>
> **SOC NOTE**: Useful supplement to the Security log for logon investigations: event 300 lists groups assigned to a new logon, which helps spot privileged group membership (T1078 Valid Accounts). On recent builds it also records LSA protection / LSA plug-in load issues relevant to credential theft attempts against LSASS (T1003.001) and malicious authentication or password filter packages (T1556.002, T1547.002). Clearing or disabling this channel can indicate defense evasion (T1070.001, T1562.002).
>

# purpose

Stores events from the `Microsoft-Windows-LSA/Operational` channel. Microsoft's syslog forwarding reference collects "Groups assigned to new login (except for well known, built-in accounts)" with the query `Microsoft-Windows-LSA/Operational!*[System[(EventID=300)]]`, excluding the SIDs S-1-5-18, S-1-5-19 and S-1-5-20. If no custom path is configured, the Event Log service writes log files under `%SYSTEMROOT%\System32\winevt\Logs`.
