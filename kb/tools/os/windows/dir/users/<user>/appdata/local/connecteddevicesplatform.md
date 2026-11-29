---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\ConnectedDevicesPlatform'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - forensics
aliases:
  - ConnectedDevicesPlatform
url: []
---

**fullpath**:C:\Users\<user>\AppData\Local\ConnectedDevicesPlatform

# description

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder belongs to the Windows Connected Devices Platform (CDP) service, which powers cross-device features like Timeline/Activity History, Nearby Share and Phone Link. Inside are per-account subfolders (e.g. `L.<user>` or an account ID) holding the `ActivitiesCache.db` SQLite database. That database records which apps, files and websites the user opened and for how long. It exists on Windows 10 1803 and later.
>
> **SOC NOTE**: High forensic value for user activity reconstruction: `ActivitiesCache.db` gives program execution and file/URL access with start/end times, even after other traces are cleaned (supports investigation of T1204 user execution, data access, and anti-forensics T1070). Parse it with tools like WxTCmd. Its absence or recent deletion can itself indicate cleanup.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
