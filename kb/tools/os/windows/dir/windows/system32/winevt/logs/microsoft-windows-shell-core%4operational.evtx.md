---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Shell-Core%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - logs/evtx
aliases:
  - Microsoft-Windows-Shell-Core%4Operational.evtx
  - Microsoft-Windows-Shell-Core/Operational
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Shell-Core%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

## simple description

> ### 2026-11-29 Claude said
> This .evtx file stores the Microsoft-Windows-Shell-Core/Operational event log channel (the %4 in the file name stands for the / in the channel name). The Windows shell writes events here about Explorer and shell startup, including processing of the Run and RunOnce registry keys at logon. You can view it in Event Viewer under Applications and Services Logs > Microsoft > Windows > Shell-Core > Operational.
>
> **SOC NOTE**: Event IDs 9705/9706 (start/finish of Run/RunOnce key enumeration) and 9707/9708 (start/finish of a command from those keys, with the command line) help detect registry-based persistence (T1547.001 Registry Run Keys / Startup Folder) and show what executed at logon, even if the Run entry was later removed.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_


