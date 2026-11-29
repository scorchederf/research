---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - powershell
  - forensics
aliases:
  - ConsoleHost_history.txt
  - PSReadLine history
url:
  - https://learn.microsoft.com/powershell/module/psreadline/about/about_psreadline
  - https://learn.microsoft.com/powershell/module/psreadline/set-psreadlineoption
  - https://learn.microsoft.com/powershell/module/psreadline/get-psreadlineoption
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_history
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

# description

The PSReadLine command history file for the PowerShell console host. PSReadLine names the file `$($Host.Name)_history.txt`, so the console host writes `ConsoleHost_history.txt` (other hosts, such as VS Code, use their own file). Related cmdlets are `Get-PSReadLineOption` and `Set-PSReadLineOption`.

## simple description

> ### 2026-11-29 Claude said
> This plain-text file contains every command a user typed into the interactive PowerShell console, written by the PSReadLine module. It persists across sessions and is not cleared when PowerShell closes. Each user has their own copy. It does not capture commands from scripts or non-interactive runs.
>
> **SOC NOTE**: One of the most valuable artifacts for reconstructing hands-on-keyboard attacker activity (T1059.001). Attackers may delete it or run `Set-PSReadLineOption -HistorySaveStyle SaveNothing` to evade (T1070.003 Clear Command History). Compare with Script Block Logging (Event ID 4104), as an empty or recently truncated file is suspicious.
>

# purpose

PSReadLine maintains a history file containing all commands and data entered at the command line; on Windows it is stored at `$Env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine`. The history is shared across sessions of the same host, isn't deleted when the session ends, and can't be managed by the `*-History` cmdlets. The history can contain sensitive data including passwords; PSReadLine filters lines containing `password`, `asplaintext`, `token`, `apikey` or `secret`, and PSReadLine 2.2.0 improves this using the AST and a SecretManagement allowlist. The path can be changed with `Set-PSReadLineOption -HistorySavePath`.


