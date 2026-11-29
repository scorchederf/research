---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-User Device Registration%4Admin.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - entra
aliases:
  - 'Microsoft-Windows-User Device Registration%4Admin.evtx'
  - 'Microsoft-Windows-User Device Registration/Admin'
  - 'User Device Registration'
url:
  - https://learn.microsoft.com/entra/identity/devices/troubleshoot-hybrid-join-windows-current
  - https://learn.microsoft.com/troubleshoot/windows-server/setup-upgrade-and-drivers/event-307-and-304-logged-for-deploying
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-User Device Registration%4Admin.evtx

# description

Event log file for the `Microsoft-Windows-User Device Registration/Admin` channel (Event Viewer: Applications and Services Logs > Microsoft > Windows > User Device Registration). It records Microsoft Entra (Azure AD) device registration and hybrid join activity; it is used together with `dsregcmd /status` for troubleshooting.

## simple description

> ### 2026-11-29 Claude said
> This log records how Windows registers or joins the device to Microsoft Entra ID (Azure AD), including hybrid join for domain-joined PCs. Errors here explain why a device is not showing as joined in the cloud. Each event contains error codes and the phase (precheck, discover, auth, join) that failed. It's a normal log to find on any modern Windows 10/11 machine.
>
> **SOC NOTE**: Useful to establish when a device was joined/registered to an Entra tenant and to spot unexpected registrations (e.g. attacker-registered devices for persistence, ATT&CK T1098.005 Device Registration). Key IDs: 304/305/307 (join failures), 201, 204, 220.
>

# purpose

Learn: the User Device Registration logs are used to locate join phase and error codes for hybrid join failures. Look for event IDs 304, 305 and 307 (join phase and error code), 305 (ADAL error codes during authentication), 201 (discovery sub-errors), 204 (join phase HTTP errors from DRS) and 220 (Windows cannot access the computer object in AD). Events 307/304 with `0x801c001d` are expected during deployment when the infrastructure is not prepared for hybrid join.


