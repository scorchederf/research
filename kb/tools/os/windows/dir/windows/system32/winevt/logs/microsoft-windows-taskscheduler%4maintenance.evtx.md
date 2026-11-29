---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-TaskScheduler%4Maintenance.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - event-log
  - task-scheduler
aliases:
  - Microsoft-Windows-TaskScheduler%4Maintenance.evtx
  - Microsoft-Windows-TaskScheduler/Maintenance
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-TaskScheduler%4Maintenance.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This file stores the Task Scheduler Maintenance log, which records what Windows Automatic Maintenance does: when the maintenance window starts and stops, and whether it could run. Automatic Maintenance is the scheduler mode that runs housekeeping tasks (updates, defrag, scans) when the PC is idle and on AC power. It is a quiet, low-volume log compared to the TaskScheduler/Operational log.
>
> **SOC NOTE**: Mostly useful for timeline context: it shows when idle maintenance windows ran, which can explain bursts of system activity. For persistence hunting (MITRE T1053.005 Scheduled Task) use the TaskScheduler/Operational log (Event IDs 106, 140, 141, 200, 201) and Security Event ID 4698 instead; attackers sometimes register tasks with MaintenanceSettings to blend into maintenance runs.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
