---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Teams'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - teams
  - directory
aliases:
  - 'Teams'
  - 'Classic Teams'
url:
  - https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/include-exclude-teams-from-antivirus-dlp
  - https://learn.microsoft.com/troubleshoot/microsoftteams/teams-administration/clear-teams-cache
  - https://learn.microsoft.com/microsoftteams/teams-client-vdi-requirements-deploy
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Teams

# description

This is the per-user installation folder of classic Microsoft Teams, which contains `update.exe` and the `current` subfolder with `teams.exe` and `squirrel.exe`. New Teams is an MSIX app installed under `C:\Program Files\WindowsApps\MSTeams_*` with user data in `%LocalAppData%\Packages\MSTeams_8wekyb3d8bbwe`; classic Teams cache data is in `%appdata%\Microsoft\Teams`.

## simple description

> ### 2026-11-29 Claude said
> This folder is where classic Microsoft Teams installed itself for each user, without needing admin rights. It contains the Squirrel updater (Update.exe) and the current Teams program version. Classic Teams has been retired in favor of new Teams, so on modern systems this folder may be a leftover.
>
> **SOC NOTE**: Because it is user-writable and trusted, it has been abused: Update.exe `--processStart`/`--update` can proxy-execute or download payloads (LOLBAS, MITRE ATT&CK T1218), and DLL side-loading into teams.exe has been seen (T1574.002). Watch for unsigned binaries here, Update.exe with unusual arguments or network URLs, and AV exclusions covering this path.
>

# purpose

Hosts the classic Teams client processes; Learn recommends adding them to antivirus and DLP exclusion lists to prevent the classic Teams app from failing to start.

# common files found

| file | description |
| --- | --- |
| `current\teams.exe` | Classic Teams client process. |
| `update.exe` | Classic Teams updater process. |
| `current\squirrel.exe` | Squirrel installer/updater process. |
