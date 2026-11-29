---
created: 2026-11-29
fullpath: 'C:\Windows\System32\WDI\LogFiles'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - diagnostics
  - logs
aliases:
  - WDI LogFiles
  - Windows Diagnostic Infrastructure logs
url: []
---

**fullpath**:C:\Windows\System32\WDI\LogFiles

# description

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder belongs to the Windows Diagnostic Infrastructure (WDI), used by the Diagnostic Policy Service to detect and troubleshoot problems automatically. It holds ETW trace files (.etl) such as boot, shutdown and resume performance traces (for example BootCKCL.etl, ShutdownCKCL.etl) and diagnostic session logs. The files are written by the system and are normally only readable by administrators or SYSTEM. They mostly support performance diagnostics.
>
> **SOC NOTE**: The boot and shutdown kernel traces (CKCL .etl) can contain process, image-load and file activity from early boot and shutdown, which can help reveal persistence or malware that runs early in startup. They are an under-used source of process execution timelines. Wiping this folder can be a sign of anti-forensics (T1070).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_
