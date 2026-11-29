---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - powershell
  - wow64
  - lolbin
aliases:
  - powershell.exe
  - Windows PowerShell (x86)
  - 32-bit Windows PowerShell
url:
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1
  - https://learn.microsoft.com/powershell/scripting/windows-powershell/starting-windows-powershell?view=powershell-7.6
  - https://learn.microsoft.com/windows/win32/winprog64/file-system-redirector
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_troubleshooting?view=powershell-7.6
---

**fullpath**:C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe

# description

This is the 32-bit build of Windows PowerShell, shown as **Windows PowerShell (x86)**, included on 64-bit versions of Windows alongside the default 64-bit version. It lives in `%windir%\SysWOW64`, the folder WOW64 redirects 32-bit processes to when they access `%windir%\System32`. It uses the same `powershell.exe` command-line interface; PowerShell 7 uses `pwsh.exe` instead.

## simple description

> ### 2026-11-29 Claude said
> This is the 32-bit copy of Windows PowerShell 5.1 on a 64-bit Windows machine. It behaves like the normal PowerShell but runs inside the WOW64 compatibility layer, so it sees the 32-bit view of System32 and the registry. Admins use it for old 32-bit modules or COM objects. A 32-bit process that launches "powershell.exe" from System32 silently gets this one.
>
> **SOC NOTE**: Attackers use the SysWOW64 PowerShell to run 32-bit shellcode/payloads (e.g. 32-bit Cobalt Strike/Metasploit stagers spawn it) and occasionally to dodge 64-bit-only monitoring (T1059.001). Flag a SysWOW64 powershell.exe parent/child on x64 hosts, especially with `-EncodedCommand`, `-WindowStyle Hidden`, `-NoProfile`, `-ExecutionPolicy Bypass` or `-Version 2` (downgrade to bypass AMSI/script block logging, T1562.010). Check Microsoft-Windows-PowerShell/Operational 4104, Windows PowerShell 400/800, Security 4688 and Sysmon 1.
>

# purpose

64-bit Windows runs the 64-bit version by default; you might run Windows PowerShell (x86) when using a module that requires the 32-bit version or when connecting remotely to a 32-bit computer. Start it from **Start** > **Windows PowerShell (x86)**. A remote session using a 32-bit configuration such as **Microsoft.PowerShell32** runs in a WOW64 process, so references to `$Env:windir\System32` are redirected to `SysWOW64`; check `$Env:PROCESSOR_ARCHITECTURE` (returns `x86`) to detect this.

# typical use cases

| usage | description |
| --- | --- |
| `powershell.exe -Command "Get-EventLog -LogName Security"` | Execute a PowerShell command in a new session. |
| `powershell.exe -Command "& {Get-WinEvent -LogName Security}"` | Run an inline script block from cmd.exe using the call operator. |
| `powershell.exe -File .\Get-Script.ps1 -Domain Central` | Run a script with parameters; `-File` must be last. |
| `powershell.exe -PSConsoleFile sqlsnapin.psc1` | Start a session and load a saved console file. |
| `powershell.exe -Version 2.0 -NoLogo -InputFormat text -OutputFormat XML` | Start a PowerShell 2.0 session with text input, XML output and no logo. |
| `powershell.exe -EncodedCommand <Base64>` | Run a Base64 (UTF-16LE) encoded command that needs complex quoting. |

# options

| option | description |
| --- | --- |
| `-File - \| <filePath> <args>` | Runs a script file (dot-sourced into the new session) with optional args, or reads commands from standard input when `-`. Must be the last parameter. |
| `-Command` | Runs `-`, a script block, or a string as PowerShell code; script blocks are only recognized when called from another PowerShell host. Results return as deserialized XML to a PowerShell parent. |
| `-ConfigurationName <string>` | Specifies a configuration endpoint, such as a default or custom remoting endpoint, in which PowerShell runs. |
| `-EncodedArguments <Base64EncodedArguments>` | Accepts Base64 (UTF-16LE) encoded command arguments for complex nested quoting. |
| `-EncodedCommand <Base64EncodedCommand>` | Accepts a Base64 (UTF-16LE) encoded command string. |
| `-ExecutionPolicy <ExecutionPolicy>` | Sets the session's execution policy and stores it in `$Env:PSExecutionPolicyPreference`; does not change the registry setting. |
| `-InputFormat {Text \| XML}` | Format of data sent to PowerShell: text strings or serialized CLIXML. |
| `-Mta` | Starts PowerShell in a multi-threaded apartment (introduced in 3.0). |
| `-NoExit` | Doesn't exit after running startup commands. |
| `-NonInteractive` | Creates a session that shouldn't require user input; interactive features cause statement-terminating errors. |
| `-NoLogo` | Hides the copyright banner at startup. |
| `-NoProfile` | Doesn't load the PowerShell profile. |
| `-OutputFormat {Text \| XML}` | Output format: text strings or serialized CLIXML. |
| `-PSConsoleFile <FilePath>` | Loads the specified PowerShell console file (created with Export-Console). |
| `-Sta` | Starts PowerShell in a single-threaded apartment (default since 3.0). |
| `-Version <PowerShell Version>` | Starts the specified installed version; valid values are 2.0 and 3.0. |
| `-WindowStyle <Window style>` | Sets the window style: `Normal`, `Minimized`, `Maximized` or `Hidden`. |
| `-Help, -?, /?` | Displays help for `powershell.exe`. |
