---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\WMI\RtBackup'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - etw
aliases:
  - RtBackup
url: []
---

**fullpath**:C:\Windows\System32\LogFiles\WMI\RtBackup

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> RtBackup is a folder under `LogFiles\WMI` that Event Tracing for Windows (ETW) uses to keep backup (.etl) files for real-time trace sessions, so events not yet delivered to a consumer survive a shutdown. It is normally owned by SYSTEM and not browsable by users. Files are named after the real-time sessions (for example EventLog-* sessions).
>
> **SOC NOTE**: May hold leftover ETW event data from real-time sessions such as event log channels, which can sometimes recover events that were not yet written to .evtx. Attackers tampering with ETW sessions or autologgers (MITRE ATT&CK T1562.006 Indicator Blocking) may affect what appears here.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
