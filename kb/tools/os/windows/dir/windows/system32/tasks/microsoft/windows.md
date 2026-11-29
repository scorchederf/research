---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Tasks\Microsoft\Windows'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - scheduled-tasks
aliases:
  - Tasks\Microsoft\Windows
url:
  - https://learn.microsoft.com/windows/win32/taskschd/tasks
  - https://learn.microsoft.com/troubleshoot/windows-client/system-management-components/task-schedular-service-is-not-available
  - https://learn.microsoft.com/windows/win32/taskschd/task-scheduler-schema
  - https://learn.microsoft.com/windows/win32/taskschd/schtasks
---

**fullpath**:C:\Windows\System32\Tasks\Microsoft\Windows

# description

This directory is the on-disk store for the Task Scheduler folder \Microsoft\Windows, where Windows' built-in scheduled tasks are kept. Tasks created with Task Scheduler are stored in task folders accessed via ITaskFolder; C:\Windows\System32\Tasks is the Task Scheduler task store. Related tools are schtasks.exe, Register-ScheduledTask and the Task Scheduler snap-in.

## simple description

> ### 2026-11-29 Claude said
> Every scheduled task on Windows is saved as an XML file under C:\Windows\System32\Tasks, with subfolders matching the folders you see in Task Scheduler. The Microsoft\Windows subfolder contains the many built-in maintenance tasks Windows ships with (Defender scans, updates, telemetry, disk cleanup and so on). Each file describes the trigger, the account it runs as, and the command it runs.
>
> **SOC NOTE**: Attackers hide persistence by adding tasks or modifying built-in ones here so they blend in (MITRE ATT&CK T1053.005 Scheduled Task). Compare XML files against a known-good baseline, check the matching `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` entries (deleted SD values hide tasks), and review Security event 4698/4702 and TaskScheduler/Operational events 106/140/200.

# purpose

- Tasks are stored in task folders; ACLs on task files and task folders can grant or deny access, and denying Local System access can cause unexpected Task Scheduler results.
- Task definitions are XML conforming to the Task Scheduler schema; they can be viewed with `schtasks /Query /XML`.
- Legacy `at` tasks appear in C:\Windows\System32\Tasks (e.g. At1, At2) and as .job files in C:\Windows\Tasks; Learn's troubleshooting guide cleans them up when the Task Scheduler service fails to start.

# common files found

| file | description |
| --- | --- |
| task files (no extension) | XML task definitions, one per task, under subfolders matching Task Scheduler folders. |
