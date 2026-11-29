---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Windows\Caches'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
aliases:
  - 'Caches'
url: []
---

**fullpath**:C:\ProgramData\Microsoft\Windows\Caches

# description

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder holds machine-wide shell caches used by Windows Explorer. It typically contains cversions.*.db files and {GUID}.*.ver*.db files that cache information about installed programs and the Start menu / shell namespace. Windows rebuilds the content automatically if deleted. Users normally never interact with it.
>
> **SOC NOTE**: Low direct forensic value, but file timestamps change when the shell cache is rebuilt (e.g. after software installs). Executables or scripts dropped here are anomalous and may indicate masquerading in a trusted ProgramData path (ATT&CK T1036.005).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_
