---
created: 2026-11-29
fullpath: 'C:\Windows\Logs\WindowsUpdate'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - logs
aliases:
  - WindowsUpdate
url:
  - https://learn.microsoft.com/windows/deployment/update/windows-update-logs
  - https://learn.microsoft.com/powershell/module/windowsupdate/get-windowsupdatelog?view=windowsserver2025-ps
---

**fullpath**:C:\Windows\Logs\WindowsUpdate

# description

C:\Windows\Logs\WindowsUpdate holds the Windows Update client diagnostic logs. Starting in Windows 8.1 and continuing in Windows 10, the Windows Update client uses Event Tracing for Windows (ETW), producing .etl trace files here instead of a plain WindowsUpdate.log. The Get-WindowsUpdateLog cmdlet (WindowsUpdate module) merges and converts them into a readable WindowsUpdate.log.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the trace logs written by the Windows Update agent as it checks for, downloads and installs updates. The files are binary .etl traces, so you need the PowerShell command Get-WindowsUpdateLog to turn them into a readable text log. Admins use them to troubleshoot failed updates.
>
> **SOC NOTE**: Useful for timelining patch status (was a vulnerability patched before compromise?) and spotting tampering with updates (MITRE ATT&CK T1562.001 Impair Defenses). Deleted or missing .etl files, or gaps, may indicate log clearing (T1070). Related logs: C:\ProgramData\USOShared\Logs and %SystemRoot%\Logs\CBS\CBS.log.

# purpose

- Contains the Windows Update client ETW diagnostic logs; use them to troubleshoot errors seen when running Windows Update.
- Get-WindowsUpdateLog creates a static copy of WindowsUpdate.log; it does not update unless the cmdlet is run again.
- Logs from Windows 10 version 1709 onward don't require a Microsoft symbol server and must be decoded on 1709 or higher.
- Related logs: UpdateSessionOrchestration.etl and NotificationUxBroker.etl in C:\ProgramData\USOShared\Logs, and CBS.log in %systemroot%\Logs\CBS.

# common files found

| file | description |
| --- | --- |
| `*.etl` | Windows Update ETW trace files, merged by Get-WindowsUpdateLog (parameter `-ETLPath`). |
