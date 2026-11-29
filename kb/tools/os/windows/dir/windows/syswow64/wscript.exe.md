---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\wscript.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - executable
  - lolbin
  - scripting
  - wsh
aliases:
  - wscript.exe
  - wscript
  - Windows Script Host
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/wscript
  - https://learn.microsoft.com/windows-server/administration/windows-commands/cscript
---

**fullpath**:C:\Windows\SysWOW64\wscript.exe

# description

wscript.exe is the Windows-based host of Windows Script Host, which runs scripts (.wsf, .vbs, .js) in various languages; this is the 32-bit copy under SysWOW64. Its console counterpart is **cscript.exe**. Learn notes Windows Server 2025 ships VBScript as a preinstalled Feature on Demand and Windows Server 2028 Preview removes VBScript (WSH and JScript remain).

## simple description

> ### 2026-11-29 Claude said
> wscript.exe runs VBScript and JScript files with a GUI host, so double-clicking a .vbs or .js file usually launches it. The SysWOW64 copy is the 32-bit version, used when a 32-bit process starts a script. It is built into Windows and does not need admin rights. Admins use it for logon scripts and small automation, but most legitimate use has moved to PowerShell.
>
> **SOC NOTE**: Heavily abused for initial access and execution (MITRE T1059.005 Visual Basic, T1059.007 JavaScript): malicious .js/.vbs/.wsf attachments, ZIP/ISO payloads and loaders like WSHRAT, Qakbot and SocGholish run via wscript. Red flags: parent is outlook.exe, winword.exe, browser or explorer.exe opening a script from Downloads/Temp/%AppData%; children such as powershell.exe, cmd.exe, rundll32.exe, mshta.exe; network connections from wscript. Check Security 4688 / Sysmon 1 command lines, and AMSI/script block telemetry. Many orgs block it by changing the .js/.vbs file association or via App Control.
>

# purpose

Runs scripts from the Windows desktop. With no script or arguments it displays the **Windows Script Host Settings** dialog for setting global scripting properties for all scripts wscript.exe runs on the computer. Administrative credentials aren't required. Double-selecting an unassociated script and choosing wscript with **Always use this program** registers it as the default host for that file type.

# typical use cases

| usage | description |
| --- | --- |
| `wscript test.vbs` | Run a script with the Windows-based host (interactive mode by default). |
| `wscript /b test.vbs` | Run a script in batch mode with no alerts, errors or prompts. |
| `wscript /e:vbscript test.admin` | Run a script with a non-registered extension by naming the engine. |
| `wscript /t:60 test.vbs` | Stop the script if it runs longer than 60 seconds. |
| `wscript /job:<identifier> file.wsf` | Run a specific job in a .wsf file. |
| `wscript /h:cscript` | Make cscript.exe the default script host. |

# options

| option    | description    |
| --- | --- |
| `scriptname` | Specifies the path and file name of the script file. |
| `/b` | Batch mode: doesn't display alerts, scripting errors, or input prompts. Opposite of `/i`. |
| `/d` | Starts the debugger. |
| `/e` | Specifies the engine used to run the script, allowing scripts with custom (unregistered) file name extensions to run; must be given every time. |
| `/h:cscript` | Registers **cscript.exe** as the default script host. |
| `/h:wscript` | Registers **wscript.exe** as the default script host (default when `/h` is omitted). |
| `/i` | Interactive mode: displays alerts, scripting errors, and input prompts. Default; opposite of `/b`. |
| `/job:<identifier>` | Runs the job identified by *identifier* in a **.wsf** script file. |
| `/logo` | Displays the Windows Script Host banner before the script runs. Default; opposite of `/nologo`. |
| `/nologo` | Doesn't display the Windows Script Host banner before the script runs. |
| `/s` | Saves the current command prompt options for the current user. |
| `/t:<number>` | Maximum time in seconds the script can run (up to 32,767); default is no limit. When exceeded, wscript interrupts the engine and ends the process. |
| `/x` | Starts the script in the debugger. |
| `ScriptArguments` | Arguments passed to the script; each must be preceded with a slash (/). |
| `/?` | Displays Help at the command prompt. |
