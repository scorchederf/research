---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Bits-Client%4Analytic.etl'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - bits
aliases:
  - Microsoft-Windows-Bits-Client%4Analytic.etl
  - Bits-Client Analytic log
url:
  - https://learn.microsoft.com/windows/win32/bits/bits-return-values
  - https://learn.microsoft.com/windows/win32/bits/what-s-new
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Bits-Client%4Analytic.etl

# description

Event Tracing log file backing the Analytic channel of the Microsoft-Windows-Bits-Client event provider. Background Intelligent Transfer Service (BITS) ships with Windows; Learn documents that BITS writes diagnostic events and points to the Application Logs\Microsoft\Windows\Bits-client\Operational log for details, but does not describe this Analytic .etl file itself.

## simple description

> ### 2026-11-29 Claude said
> This is a trace file for the Analytic (high-volume, normally disabled) channel of the BITS client event log. BITS is the Windows service that downloads and uploads files in the background, used by Windows Update and many applications. Analytic channels are only written when someone enables them in Event Viewer (Show Analytic and Debug Logs), and they are stored as .etl rather than .evtx. If present and populated, it holds detailed records of BITS job activity.
>
> **SOC NOTE**: BITS is abused for stealthy download and persistence (MITRE ATT&CK T1197 BITS Jobs) via bitsadmin or PowerShell Start-BitsTransfer. The Bits-Client Operational log (event IDs 3, 4, 59, 60 show job creation, URL and completion) is the main artifact; this Analytic log adds detail when enabled. An unexpectedly enabled or cleared analytic log can be a lead.
>

# purpose

Learn documents that BITS (version 3.0 and later) adds diagnostic and troubleshooting events to the event log, and that details for errors such as BG_E_VALIDATION_FAILED can be viewed in Event Viewer under Application Logs\Microsoft\Windows\Bits-client\Operational. The Analytic channel file itself is not described.


