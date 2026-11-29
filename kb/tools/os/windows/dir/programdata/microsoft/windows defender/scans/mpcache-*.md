---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Windows Defender\Scans\mpcache-*'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - defender
aliases:
  - 'mpcache-*'
url: []
---

**fullpath**:C:\ProgramData\Microsoft\Windows Defender\Scans\mpcache-*

# description

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

## simple description

> ### 2026-11-29 Claude said
> mpcache-* files are internal cache files of Microsoft Defender Antivirus stored in the protected Scans folder. They hold scan cache data the engine uses to avoid rescanning files that were already found clean, speeding up later scans. The names usually include a hash and an index suffix. They are managed by MsMpEng.exe and are not meant to be edited.
>
> **SOC NOTE**: Access is restricted to SYSTEM/Defender; tampering or deletion by other processes may indicate defense evasion (ATT&CK T1562.001). The adjacent Scans\History folder holds detection history useful for investigations; the mpcache files themselves are proprietary and rarely parsed.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_


