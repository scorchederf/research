---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - forensics
aliases:
  - Recent
  - Recent Items
  - CSIDL_RECENT
url:
  - https://learn.microsoft.com/windows/deployment/usmt/usmt-recognized-environment-variables
  - https://learn.microsoft.com/uwp/api/windows.storage.userdatapaths.recent?view=winrt-28000
  - https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/resolve-new-teams-launch-issues
  - https://learn.microsoft.com/answers/a/1989869
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent

# description

The Recent Items folder is the per-user file-system directory that contains shortcuts to the user's most recently used documents (CSIDL_RECENT). The Windows shell maintains it; `UserDataPaths.Recent` returns its path. It also holds the AutomaticDestinations folder used for taskbar and Start Jump Lists.

## simple description

> ### 2026-11-29 Claude said
> Every time a user opens a file or folder through Explorer or most apps, Windows drops a .lnk shortcut here. The folder also contains AutomaticDestinations and CustomDestinations, which store per-application Jump Lists. It roams with the user profile.
>
> **SOC NOTE**: Key user-activity artifact: LNK files keep target path, volume serial, MAC times and sometimes network share names, proving a file was opened even after deletion (useful for T1005, T1039, insider/exfil cases). Jump lists record files opened by specific apps (e.g. RDP mstsc history). Attackers may wipe this folder (T1070.004); Explorer "Clear history" also empties it.
>

# purpose

- Contains shortcuts to the user's most recently used documents; typical path `C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Recent`.
- `%AppData%\Microsoft\Windows\Recent\AutomaticDestinations` stores recent items for Jump Lists; deleting its files clears recent items for all applications.
- The user needs Read access to this folder (new Teams launch requirement).

# common files found

| file | description |
| --- | --- |
| `AutomaticDestinations` | Recent items shown in taskbar/Start Jump Lists. |
