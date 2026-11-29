---
created: 2026-11-29
fullpath: 'C:\Windows\System32\explorer.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - shell
aliases:
  - explorer.exe
  - Windows Explorer
  - File Explorer
url:
  - https://learn.microsoft.com/windows/win32/shell/developing-with-windows-explorer
  - https://learn.microsoft.com/windows/win32/shell/debugging-with-the-shell
  - https://learn.microsoft.com/troubleshoot/windows-client/shell-experience/application-shortcuts-show-blank-icons
---

**fullpath**:C:\Windows\System32\explorer.exe

# description

Explorer.exe is Windows Explorer (File Explorer), the Windows resource-browsing and management application that also hosts the desktop and taskbar. It ships with every Windows installation. It can be spawned as a separate process with `ShellExecuteEx`, and its client area can be hosted by other applications through the `IExplorerBrowser` interface.

## simple description

> ### 2026-11-29 Claude said
> Explorer.exe is the Windows shell. It draws the desktop, taskbar and Start experience, and also opens File Explorer windows for browsing files. A normal user session has one long-running explorer.exe started at logon by userinit.exe, and programs a user launches by double-click usually have explorer.exe as their parent. The real file lives in C:\Windows (this System32 copy is less common), so the path matters when you are judging whether a binary is legitimate.
>
> **SOC NOTE**: Watch for explorer.exe running from unusual paths, more than one explorer.exe per session without the separate-process setting, or explorer.exe making odd network connections. These can point to masquerading (T1036.005) or process injection (T1055). Parent PID spoofing often uses explorer.exe as the fake parent (T1134.004). Its per-user artifacts, such as ShellBags, RecentDocs, UserAssist and Jump Lists, are key evidence of user activity.
>

# purpose

Learn describes Windows Explorer as accessible as an integrated whole through Explorer.exe. Open Explorer windows can be found and controlled with `IShellWindows` (CLSID_ShellWindows), and new instances created with `IWebBrowser2` (CLSID_ShellBrowserWindow). Setting `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\DesktopProcess = 1` makes the desktop and taskbar run in one Explorer.exe process and other folder windows run in another. Restarting explorer.exe (End task, then **Run new task** `explorer.exe`) is a documented step for clearing the icon cache.

# typical use cases

| usage | description |
| --- | --- |
| `explorer.exe` | Restart Windows Explorer from Task Manager **Run new task** after ending it, for example to rebuild the icon cache. |

# options

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_
