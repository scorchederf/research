---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - windows-terminal
  - configuration
aliases:
  - settings.json
  - Windows Terminal settings file
url:
  - https://learn.microsoft.com/windows/terminal/install
  - https://learn.microsoft.com/windows/terminal/faq
  - https://learn.microsoft.com/windows/terminal/troubleshooting
  - https://learn.microsoft.com/windows/terminal/customize-settings/startup
  - https://learn.microsoft.com/windows/terminal/customize-settings/profile-general
---

**fullpath**:C:\Users\<user>\AppData\Local\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json

# description

`settings.json` is the user settings file of the stable (Microsoft Store packaged) release of Windows Terminal, found at `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`. Preview, Canary and unpackaged builds keep their own `settings.json` in different folders. A read-only, auto-generated `defaults.json` holds the default settings, and JSON fragment extensions can store profiles and color schemes in separate files.

## simple description

> ### 2026-11-29 Claude said
> This is the per-user configuration file for Windows Terminal. It stores the profiles (which shells open, e.g. PowerShell, cmd, WSL, SSH), key bindings, appearance and startup behaviour. Each profile has a `commandline` that Terminal runs when the tab opens. Users normally edit it through the Settings UI, but it is plain JSON and can be changed with any editor.
>
> **SOC NOTE**: Because each profile's `commandline` can run any executable, batch file or SSH command, and `startOnUserLogin` can launch Terminal at logon, an attacker can tamper with this file for persistence or to run code when the user opens a tab (MITRE ATT&CK T1546 Event Triggered Execution / T1547 Boot or Logon Autostart). Check file modification times and look for unusual `commandline` values, hidden profiles or encoded PowerShell. It also shows which shells, WSL distros and SSH hosts the user works with.
>

# purpose

Holds the user's Windows Terminal settings. Holding Shift while selecting **Settings** opens the file in the default text editor; holding Alt opens `defaults.json`, which is auto-generated and ignores edits. Global properties such as `defaultProfile` and `startOnUserLogin` go at the root of the file, and profiles go in the `list` of profile objects with properties such as `commandline` and `startingDirectory`. Deleting `settings.json` (and `state.json` in the same folder for version 1.10 or later) makes Terminal regenerate default settings.


