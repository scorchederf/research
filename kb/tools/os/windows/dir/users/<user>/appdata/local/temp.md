---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Temp'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - temp
aliases:
  - Temp
  - '%TEMP%'
  - '%TMP%'
url:
  - https://learn.microsoft.com/windows/deployment/usmt/usmt-recognized-environment-variables
  - https://learn.microsoft.com/windows/win32/api/fileapi/nf-fileapi-gettemppatha
  - https://learn.microsoft.com/troubleshoot/outlook/performance/outlook-exe-log-file-in-temp-folder-consumes-too-much-space
  - https://learn.microsoft.com/windows-server/administration/windows-commands/flattemp
---

**fullpath**:C:\Users\<user>\AppData\Local\Temp

# description

The per-user temporary folder, the typical target of the TEMP and TMP environment variables (`%USERPROFILE%\AppData\Local\Temp`). Windows APIs such as GetTempPath resolve it from TMP, then TEMP, then USERPROFILE, then the Windows directory. On Remote Desktop Session Host servers, flattemp controls whether per-session subfolders are created.

## simple description

> ### 2026-11-29 Claude said
> This is the user's Temp folder, where Windows and applications drop temporary files: installer payloads, extracted archives, browser and Office temp files, logs and scratch data. You can open it by typing `%temp%` in Run. Files here often persist long after they are needed. Any program running as the user can write here without admin rights.
>
> **SOC NOTE**: One of the most common staging and execution locations for malware: droppers, loaders, extracted ZIP/ISO contents and scripts often run from `%TEMP%` (T1204, T1059, T1105 Ingress Tool Transfer). Alert on executables or scripts launched from Temp, and check file creation times against the incident timeline. Attackers also clear it to remove evidence (T1070.004).
>

# purpose

Per Learn, TEMP and TMP point to the temporary folder for the user, typically `%USERPROFILE%\AppData\Local\Temp`. GetTempPath returns the first of TMP, TEMP, USERPROFILE or the Windows directory without checking that the path exists. Applications write temporary and log files here; for example, Outlook TCOTrace logging writes a large Outlook.exe.log in the %Temp% folder. On RD Session Host, `flattemp /disable` places each session's temp folder in a separate subfolder named by session ID.

# common files found

| file | description |
| --- | --- |
| `Outlook.exe.log` | Outlook TCOTrace log created when TCOTrace debugging is enabled; can grow beyond 1 GB. |
