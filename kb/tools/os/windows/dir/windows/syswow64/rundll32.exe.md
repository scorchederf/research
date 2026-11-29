---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\rundll32.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - lolbin
aliases:
  - rundll32.exe
  - Rundll32
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/rundll32
  - https://learn.microsoft.com/windows-server/administration/windows-commands/rundll32-printui
  - https://learn.microsoft.com/windows-hardware/drivers/install/invoking-a-device-properties-dialog-box-from-a-command-line-prompt
  - https://learn.microsoft.com/windows/win32/shell/executing-control-panel-items
  - https://learn.microsoft.com/windows/win32/shell/passportwizardrundll
---

**fullpath**:C:\Windows\SysWOW64\rundll32.exe

# description

32-bit (WOW64) copy of Rundll32, which loads and runs 32-bit DLLs by calling an exported entry point. Built into Windows; commonly used with printui.dll,PrintUIEntry, devmgr.dll,DeviceProperties_RunDLL and shell32.dll,Options_RunDLL.

## simple description

> ### 2026-11-29 Claude said
> rundll32.exe is a Windows host program that runs a function inside a DLL as if it were a program. The copy in SysWOW64 is the 32-bit version used on 64-bit Windows. Windows itself uses it for control panel pages, printer setup and many shell actions. It only works with DLL functions written to be called this way.
>
> **SOC NOTE**: Heavily abused proxy-execution LOLBin (MITRE ATT&CK T1218.011): running malicious DLLs, javascript: protocol tricks, comsvcs.dll MiniDump to dump LSASS (T1003.001), and Cobalt Strike sacrificial processes (SysWOW64 rundll32 with no arguments is a classic beacon indicator). Hunt for rundll32 with no command line, DLLs from user-writable paths, unusual network connections, or ordinal exports.
>

# purpose

Learn documents that Rundll32 loads and runs 32-bit DLLs, has no configurable settings, and can only call functions from a DLL explicitly written to be called by Rundll32; help is provided by the specific DLL being run.

# typical use cases

| usage | description |
| --- | --- |
| `rundll32 printui.dll,PrintUIEntry /?` | Display in-product help for the printer configuration entry point. |
| `rundll32 printui.dll,PrintUIEntry /k /n "printer"` | Print a test page on a printer. |
| `rundll32.exe devmgr.dll,DeviceProperties_RunDLL /DeviceID root\system\0000` | Open the Device Manager properties dialog for a device instance. |
| `rundll32.exe shell32.dll,Options_RunDLL 7` | Open the Folder Options View page. |
| `rundll32.exe netplwiz.dll,PassportWizardRunDll` | Launch the Passport Wizard. |

# options

| option | description |
| --- | --- |
| `<DLLname>` | DLL (and entry point, e.g. `printui.dll,PrintUIEntry`) to load and run. |
| `printui.dll,PrintUIEntry` | Displays the printer user interface and automates printer configuration tasks. |

