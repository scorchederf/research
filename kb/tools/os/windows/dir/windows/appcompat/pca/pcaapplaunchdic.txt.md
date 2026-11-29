---
created: 2026-11-29
fullpath: 'C:\Windows\appcompat\pca\PcaAppLaunchDic.txt'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - pca
  - appcompat
  - forensics
aliases:
  - "PcaAppLaunchDic.txt"
url: []
---

**fullpath**:C:\Windows\appcompat\pca\PcaAppLaunchDic.txt

# description

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

## simple description

> ### 2026-11-29 Claude said
> `PcaAppLaunchDic.txt` is a text log written by the Program Compatibility Assistant (PCA) service on Windows 11 22H2 and later. Each line records the full path of an executable launched (typically from Explorer) followed by a UTC timestamp of the last launch. A companion `PcaGeneralDb0.txt` holds more detailed compatibility records.
>
> **SOC NOTE**: New execution-evidence artifact (supports MITRE ATT&CK T1204 User Execution investigations): shows programs run by users with last-run time, even after the binary is deleted. Combine with Prefetch, Amcache and ShimCache; note it is only present on Windows 11 22H2+ and mostly logs GUI-launched executables.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

