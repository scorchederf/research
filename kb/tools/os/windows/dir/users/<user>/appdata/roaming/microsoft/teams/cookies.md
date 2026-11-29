---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Teams\Cookies'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - teams
aliases:
  - Cookies
  - Classic Teams cache
url:
  - https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/clear-teams-cache
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Teams\Cookies

# description

Cookies is part of the classic Microsoft Teams (Electron) client data stored under `%appdata%\Microsoft\Teams`. Learn documents clearing this whole directory as the classic Teams cache-clear procedure; new Teams stores its data under `%userprofile%\appdata\local\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams` instead. The Cookies file itself is not described on Learn.

## simple description

> ### 2026-11-29 Claude said
> Classic Teams was built on Electron/Chromium, and Cookies is its Chromium SQLite cookie database. It holds session cookies for Teams and Microsoft sign-in domains, including authentication tokens. New Teams (MSTeams package) does not use this location.
>
> **SOC NOTE**: Infostealers and red-team tools target this file to steal session cookies and hijack M365 sessions, bypassing MFA (T1539, T1550.004). Unexpected processes reading it, or copies of it elsewhere, are suspicious. Classic Teams also stored tokens in plaintext in related files, which was publicly reported in 2022.
>

# purpose

- Located in the classic Teams data folder `%appdata%\Microsoft\Teams`; to clear the classic Teams cache, quit Teams, delete all files and folders in that directory, and restart Teams.
- Specific role of the Cookies item: _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
