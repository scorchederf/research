---
created: 2026-11-29
fullpath: 'C:\Windows\System32\SleepStudy'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - power
aliases:
  - SleepStudy
url:
  - https://learn.microsoft.com/windows-hardware/design/device-experiences/modern-standby-sleepstudy
  - https://learn.microsoft.com/windows-hardware/design/device-experiences/powercfg-command-line-options
  - https://learn.microsoft.com/windows-hardware/drivers/network/wdi-information-collection-for-bugs
---

**fullpath**:C:\Windows\System32\SleepStudy

# description

Folder used by SleepStudy, the Windows diagnostics feature for Modern Standby battery life. SleepStudy reports are generated with the built-in powercfg.exe /sleepstudy command; related options are /batteryreport, /systempowerreport and /srumutil.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the trace data Windows collects for SleepStudy, a feature that tracks what happens while a laptop or tablet is in Modern Standby (screen off but connected). Windows logs which apps, drivers and devices kept the system awake. Running powercfg /sleepstudy turns this data into an HTML report. The files are usually ETL traces collected automatically by the system.
>
> **SOC NOTE**: SleepStudy data and the generated report show per-session activity of processes and devices during standby, which can corroborate that a machine was active (e.g. network or process activity) at a given time. It complements SRUM (powercfg /srumutil) as a power and usage timeline source.
>

# purpose

Learn documents that SleepStudy events are always on but only collected for Modern Standby sessions longer than 10 minutes, are persistent so they can be inspected postmortem, and are maintained for the last 7 days; reports cover the last 3 days by default (up to 28 with /duration). The report breaks down which modules keep the system out of its lowest power state (DRIPS). The folder layout itself is not described.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

