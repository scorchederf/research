---
created: 2026-11-29
fullpath: 'C:\Users\Public\Downloads'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - profile
aliases:
  - 'Downloads'
  - 'Public Downloads'
url:
  - https://learn.microsoft.com/uwp/api/windows.storage.systemdatapaths.publicdownloads?view=winrt-28000
  - https://learn.microsoft.com/uwp/api/windows.storage.systemdatapaths.public?view=winrt-28000
---

**fullpath**:C:\Users\Public\Downloads

# description

The Public Downloads folder is the machine-wide Downloads folder inside the Public profile. Windows exposes its path to apps through the `SystemDataPaths.PublicDownloads` property in the `Windows.Storage` namespace. It sits in the Public folder, which typically contains additional public folders such as Public Documents and Public Pictures.

## simple description

> ### 2026-11-29 Claude said
> C:\Users\Public\Downloads is a shared download folder that every user on the computer can read and write. It is part of the Public profile, which Windows uses for files meant to be shared among all local accounts. Normal users rarely use it, so it is usually empty or nearly empty.
>
> **SOC NOTE**: Because it is world-writable and exists on every system, attackers often stage tools, payloads and scripts in C:\Users\Public\* (MITRE ATT&CK T1105 Ingress Tool Transfer, T1074.001 Local Data Staging). Executables or scripts launched from this path deserve review; check Sysmon 1/11, Defender alerts, Zone.Identifier ADS and MFT timestamps.
>

# purpose

Provides the Public Downloads folder on the machine; apps can retrieve its full path with `SystemDataPaths.PublicDownloads`.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
