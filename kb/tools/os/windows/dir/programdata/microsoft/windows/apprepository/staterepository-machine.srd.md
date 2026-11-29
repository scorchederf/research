---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Windows\AppRepository\StateRepository-Machine.srd'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - appx
aliases:
  - StateRepository-Machine.srd
url:
---

**fullpath**:C:\ProgramData\Microsoft\Windows\AppRepository\StateRepository-Machine.srd

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> StateRepository-Machine.srd is the machine-wide database of the Windows State Repository service (StateRepository), which tracks installed AppX/MSIX packages, their registrations per user, app entry points and related app-model state. It is a SQLite-format database stored in the AppRepository folder alongside the package manifests copied there at install time. The AppX Deployment Service (AppXSvc) and the Start menu, Store and shell components read and write it constantly. Corruption of this file is a known cause of Start menu, Store and modern app failures.
>
> **SOC NOTE**: Forensically valuable: it can be opened with SQLite tools (copy with its -wal/-shm files) to show which packaged apps were installed, for which user SIDs, and when, including sideloaded MSIX packages abused for malware delivery (T1204.002, MSIX/AppInstaller abuse). Correlate with the AppXDeploymentServer/Operational event log. The file is locked while the service runs, so collect it from a VSS snapshot or offline image.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
