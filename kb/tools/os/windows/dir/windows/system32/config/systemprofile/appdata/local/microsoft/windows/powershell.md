---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\systemprofile\AppData\Local\Microsoft\Windows\PowerShell'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - powershell
aliases:
  - PowerShell analysis cache (SYSTEM)
url:
  - https://learn.microsoft.com/powershell/scripting/dev-cross-plat/performance/startup-performance
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_environment_variables
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_windows_powershell_5.1?view=powershell-5.1
---

**fullpath**:C:\Windows\System32\config\systemprofile\AppData\Local\Microsoft\Windows\PowerShell

# description

The Windows PowerShell 5.1 local data folder for the LocalSystem profile. It holds the PowerShell analysis cache (`ModuleAnalysisCache`) and startup profile data, which Windows PowerShell creates and recreates automatically.

## simple description

> ### 2026-11-29 Claude said
> This is the Windows PowerShell data folder for the built-in SYSTEM account rather than a normal user. When PowerShell runs as SYSTEM (services, scheduled tasks, management agents), it stores its module analysis cache and startup data here. The files help PowerShell find commands faster. They are rebuilt if deleted.
>
> **SOC NOTE**: Activity in this folder shows that PowerShell ran as SYSTEM, which is common for attackers after privilege escalation or via PsExec/services (T1059.001 PowerShell, T1569.002 Service Execution). File timestamps on `ModuleAnalysisCache` and `StartupProfileData-*` give rough times of SYSTEM PowerShell use. Note the SYSTEM PSReadLine history is under the Roaming path, not here.
>

# purpose

Windows PowerShell 5.1 stores its module analysis cache under `$Env:LOCALAPPDATA\Microsoft\Windows\PowerShell`; for the system profile this is `$env:windir\System32\Config\SystemProfile\AppData\Local\Microsoft\Windows\PowerShell`. The cache is read at startup while searching for a command and written on a background thread after a module is imported. If the PowerShell console crashes during startup, deleting `ModuleAnalysisCache-*` and `StartupProfileData-*` files here can fix it; the cache is recreated on next start. The location can be changed with `$env:PSModuleAnalysisCachePath`.

# common files found

| file | description |
| --- | --- |
| `ModuleAnalysisCache` / `ModuleAnalysisCache-*` | Cache of data about modules and the commands they export; filename may include a hexadecimal suffix per installation. |
| `StartupProfileData-*` | Startup profile data; safe to delete when troubleshooting startup crashes. |
