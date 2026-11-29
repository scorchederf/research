---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - startup
  - persistence
aliases:
  - "Startup"
  - "shell:startup"
  - "Startup folder"
url:
  - https://learn.microsoft.com/windows/win32/w8cookbook/startup-apps
  - https://learn.microsoft.com/windows/win32/cimwin32prov/win32-startupcommand
  - https://learn.microsoft.com/answers/a/12750213
  - https://learn.microsoft.com/answers/a/8053252
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup

# description

The per-user Startup folder under the Start menu (opened with `shell:startup`) launches its contents automatically when the user signs in. Along with the Run/RunOnce registry keys and the public (All Users) Startup folder it is one of the startup-app mechanisms Windows tracks in the Task Manager Startup tab and WMI `Win32_StartupCommand`.

## simple description

> ### 2026-11-29 Claude said
> Anything placed in this folder, usually shortcuts (.lnk) but also scripts or executables, starts each time this user logs on. Users and installers use it to auto-start apps such as Outlook. It only affects the one user; a separate common Startup folder under ProgramData applies to everyone.
>
> **SOC NOTE**: Classic persistence location (MITRE ATT&CK T1547.001 Registry Run Keys / Startup Folder): malware drops .lnk, .bat, .vbs, .js or .exe files here. Monitor file creation events (Sysmon 11) in this path, review it with Autoruns, and check Task Manager's Startup tab and `Win32_StartupCommand` output.
>

# purpose

Learn classifies the Startup folders under the Start menu (per-user and public) as a startup-app mechanism alongside Run and RunOnce registry keys. Task Manager's Startup tab lists these apps with an impact rating (High/Medium/Low based on CPU and disk I/O at startup) and lets users disable them. WMI `Win32_StartupCommand` enumerates autostart programs regardless of location, including the per-user Start Menu\Programs\Startup folder. Per Learn Q&A, programs requiring elevation cannot be launched from the Startup folder or Run keys while UAC is enabled; a logon scheduled task is the alternative.

# common files found

| file | description |
| --- | --- |
| `*.lnk` | Shortcuts to programs to start at sign-in, for example one created via `shell:startup` > New > Shortcut. |
