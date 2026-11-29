---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Network\Downloader'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - bits
aliases:
  - Downloader
  - BITS cache folder
  - %AllUsersProfile%\Microsoft\Network\Downloader
url:
  - https://learn.microsoft.com/windows/win32/vss/in-box-vss-writers
  - https://learn.microsoft.com/troubleshoot/mem/configmgr/update-management/troubleshoot-issues-with-wsus-client-agents
  - https://learn.microsoft.com/windows/win32/bits/background-intelligent-transfer-service-portal
---

**fullpath**:C:\ProgramData\Microsoft\Network\Downloader

# description

Data folder of the Background Intelligent Transfer Service (BITS), built into Windows. Learn names %AllUsersProfile%\Microsoft\Network\Downloader\Cache as the default BITS cache location and the BITS state files qmgr0.dat and qmgr1.dat. Related tools: bitsadmin and the BITS PowerShell cmdlets.

## simple description

> ### 2026-11-29 Claude said
> This folder is where the BITS service keeps its job queue database and cache. Every BITS transfer job (Windows Update, Edge, Office, third-party updaters, or a user running bitsadmin) is recorded here until it completes. On Windows 10 and later the queue is stored in qmgr.db (an ESE database), while older systems used qmgr0.dat/qmgr1.dat. Normal users cannot browse it; it is owned by the system.
>
> **SOC NOTE**: Key forensic artifact for MITRE ATT&CK T1197 (BITS Jobs): parsing qmgr.db/qmgr*.dat can reveal job names, remote URLs, local destination paths and notify command lines, even after the job ran. Correlate with Microsoft-Windows-Bits-Client/Operational events 3, 59, 60 and with bitsadmin /list /allusers /verbose.
>

# purpose

Learn documents this location as the BITS data area: the BITS VSS writer excludes the BITS cache folder (default %AllUsersProfile%\Microsoft\Network\Downloader\Cache), the BITS state files (qmgr0.dat and qmgr1.dat), the BITS debug log file and partially downloaded files from backup. Pre-Windows Vista, BITS fails to start with ERROR_PATH_NOT_FOUND (0x80070003) if %ALLUSERSPROFILE%\Microsoft\Network doesn't exist.

# common files found

| file | description |
| --- | --- |
| `Cache` | Default BITS cache folder. |
| `qmgr0.dat` | BITS state file. |
| `qmgr1.dat` | BITS state file. |

