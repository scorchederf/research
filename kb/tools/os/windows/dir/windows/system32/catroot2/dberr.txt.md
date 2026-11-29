---
created: 2026-11-29
fullpath: 'C:\Windows\System32\catroot2\dberr.txt'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - catroot2
  - windows-update
aliases:
  - dberr.txt
url: []
---

**fullpath**:C:\Windows\System32\catroot2\dberr.txt

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> dberr.txt is a plain-text error log written by the Cryptographic Services (CryptSvc) catalog database engine in the catroot2 folder. catroot2 holds the catalog database (catdb) that Windows uses to verify signatures of system files, drivers and updates. When the catalog database hits errors (corruption, locking, failed catalog adds during updates), entries are appended to dberr.txt. It is mostly useful when troubleshooting Windows Update or driver installation failures.
>
> **SOC NOTE**: Limited direct security value, but entries show when catalog files were added or failed to be added, which can corroborate timelines of update or driver installation. Tampering with catalog/signature infrastructure relates to T1553 (Subvert Trust Controls); unexpected catalog errors around the time of a suspicious driver install are worth correlating with CodeIntegrity and System 7045 events.
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
