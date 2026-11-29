---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\Tasks'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - task-scheduler
  - persistence
aliases:
  - Tasks
  - SysWOW64\Tasks
url: []
---

**fullpath**:C:\Windows\SysWOW64\Tasks

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder exists on 64-bit Windows as the 32-bit (WOW64) view of the scheduled tasks folder. The real task store is C:\Windows\System32\Tasks, where each scheduled task is saved as an XML file; 32-bit programs that look in System32\Tasks are normally redirected here by the WOW64 file system redirector. On most systems it is empty or holds only a few files written by 32-bit installers.
>
> **SOC NOTE**: Task XML files appearing here, especially ones not mirrored in System32\Tasks or the TaskCache registry keys, are unusual and can indicate a 32-bit tool or malware creating scheduled tasks for persistence (MITRE T1053.005). Review file creation times, the <Command>/<Arguments> elements and author fields, and correlate with Security event 4698 and TaskScheduler/Operational event 106.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
