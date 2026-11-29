---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\WebCache\WebCacheV01.dat'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - forensics/browser
aliases:
  - WebCacheV01.dat
url: []
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\WebCache\WebCacheV01.dat

# description

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

## simple description

> ### 2026-11-29 Claude said
> WebCacheV01.dat is a per-user ESE (Extensible Storage Engine) database used by Internet Explorer, legacy Edge and other WinINet-based components to store browsing history, cache entries, cookies and download records. It lives in each user's local AppData and is normally locked while the user is logged on, held open by taskhostw/dllhost. Analysts usually copy it with a VSS snapshot or raw-copy tool and parse it with ESE viewers.
>
> **SOC NOTE**: High forensic value for T1217 (Browser Information Discovery) investigations and for reconstructing web/file access: it records URLs visited, file:/// accesses to local and network files, and download history even for apps that use WinINet (including some malware). Attackers may delete or tamper with it to hide activity (T1070.004).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_


