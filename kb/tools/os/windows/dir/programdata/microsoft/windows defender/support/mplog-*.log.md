---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Windows Defender\Support\MPLog-*.log'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - defender
  - log
aliases:
  - MPLog-*.log
  - MPLog
url:
---

**fullpath**:C:\ProgramData\Microsoft\Windows Defender\Support\MPLog-*.log

# description

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

## simple description

> ### 2026-11-29 Claude said
> MPLog files are text diagnostic logs written by Microsoft Defender Antivirus (MsMpEng.exe) in its Support folder. They record engine and signature updates, scan activity, detections, remediation actions, exclusions-related information and performance data such as files scanned during real-time protection. The file name includes a timestamp, for example `MPLog-20240101-123456.log`. Defender rotates them, so several may exist.
>
> **SOC NOTE**: Valuable forensic artifact: MPLog can show detections and threat names even after the Defender Operational event log was cleared, and often lists process image paths that were scanned, giving evidence of execution of tools like Mimikatz or ransomware (supports investigation of T1562.001 Impair Defenses and T1070). Collect it with `MpCmdRun -GetFiles` output or directly; review lines around "DETECTION", "threat" and exclusion changes.
> _Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
