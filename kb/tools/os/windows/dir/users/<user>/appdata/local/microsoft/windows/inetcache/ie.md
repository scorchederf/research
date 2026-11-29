---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\IE'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - browser
aliases:
  - IE
  - INetCache
  - Temporary Internet Files
url:
  - https://learn.microsoft.com/troubleshoot/outlook/performance/outlook-could-not-create-the-work-file-error-when-starting
  - https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/resolve-new-teams-launch-issues
  - https://learn.microsoft.com/windows/deployment/usmt/usmt-recognized-environment-variables
  - https://learn.microsoft.com/system-center/dpm/back-up-workstations?view=sc-dpm-2025
  - https://learn.microsoft.com/uwp/api/windows.storage.userdatapaths.internetcache?view=winrt-28000
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\IE

# description

INetCache is the per-user Temporary Internet Files (internet cache) folder used by the Windows Internet (WinINet) API and Internet Explorer; on Windows 8.1 and later the `Cache` shell folder points to `%USERPROFILE%\AppData\Local\Microsoft\Windows\INetCache`. The IE subfolder is the Internet Explorer/WinINet content cache inside it. Related folders are INetCookies and History.

## simple description

> ### 2026-11-29 Claude said
> INetCache\IE is where Internet Explorer and any app using the WinINet library (Office, Outlook, legacy apps, some malware) store downloaded web content. It contains randomly named 8-character subfolders holding cached files, indexed by WebCacheV01.dat in AppData\Local\Microsoft\Windows\WebCache. Edge (Chromium) does not use it, but IE mode and many Windows components still do.
>
> **SOC NOTE**: Evidence of web downloads by WinINet clients: payloads fetched via certutil, Office remote templates, mshta or malicious documents often leave copies here (T1105, T1204, T1221). Correlate file names and timestamps with WebCacheV01.dat entries. Outlook also stores opened attachments in INetCache\Content.Outlook.
>

# purpose

- Common repository for temporary Internet files for the user (CSIDL_INTERNET_CACHE / `InternetCache` known folder); `UserDataPaths.InternetCache` returns this path and it is the folder used by the Windows Internet API.
- Location is set by the `Cache` value (REG_EXPAND_SZ) under `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders`; default on Windows 10/8.1 is `%USERPROFILE%\AppData\Local\Microsoft\Windows\INetCache`. An invalid value causes Outlook "could not create the work file" errors.
- The folder must not be a reparse point and the user needs Read access, or new Teams may fail to start.
- Listed by DPM as the "Temporary Internet Files" well-known folder.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
