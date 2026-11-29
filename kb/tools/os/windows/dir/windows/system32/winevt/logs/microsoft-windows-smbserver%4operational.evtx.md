---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-SMBServer%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - evtx
  - smb
aliases:
  - Microsoft-Windows-SMBServer/Operational
  - SMBServer Operational log
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/networking/troubleshoot-event-id-1020-warnings-file-server
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-SMBServer%4Operational.evtx

# description

This file backs the **Microsoft-Windows-SMBServer/Operational** event log, where the Server Message Block (SMB) server component of Windows logs operational events with the source **SMB-Server**. It is viewed in Event Viewer under Applications and Services Logs and is used to troubleshoot SMB file server performance and availability.

## simple description

> ### 2026-11-29 Claude said
> This is the operational event log of the Windows SMB file-sharing server, the service that serves shared folders (`\\server\share`). It records server-side SMB events such as slow storage operations, connection and authentication problems, encryption/signing rejections and share access issues. It exists on both servers and workstations, because every Windows machine can share files. Many events name the client IP, user and share involved.
>
> **SOC NOTE**: Helps investigate lateral movement over SMB/admin shares (T1021.002), SMBv1 use, and unauthenticated or rejected access attempts; client name/IP, user and share fields complement Security 5140/5145. Clearing of this log (Security 1102 / System 104) during an incident is suspicious.
>

# purpose

The log contains events such as:

| event ID | description |
| --- | --- |
| 1020 | File system operation has taken longer than expected (warning threshold 15000 ms); lists client name/address, user name, session ID, share name, file name, SMB command and duration. Typically indicates a storage problem, not SMB. |
| 1031 | The server detected a problem and captured a live kernel dump to collect debug information. |
| 1032 | The server detected a problem but was unable to capture a live kernel dump. |

Live kernel dump files are written to `%SystemRoot%\LiveKernelReports`.
