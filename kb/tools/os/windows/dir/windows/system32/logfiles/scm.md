---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\Scm'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - services
  - logs
aliases:
  - Scm
url: []
---

**fullpath**:C:\Windows\System32\LogFiles\Scm

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder belongs to the Service Control Manager (SCM), the Windows component (services.exe) that starts, stops and tracks services. On modern Windows it contains small files, typically named with GUIDs, that the SCM uses to record service and driver state/trigger information across boots rather than human-readable text logs. It is created and maintained by the operating system and normally needs no admin attention.
>
> **SOC NOTE**: Minor forensic artifact: file creation and modification times in this folder can corroborate service installation or service state changes around an incident (MITRE T1543.003 Create or Modify System Process: Windows Service). Primary evidence for service creation remains System event 7045, Security 4697 and the HKLM\SYSTEM\CurrentControlSet\Services registry key; use this folder only as supporting timeline data.
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
