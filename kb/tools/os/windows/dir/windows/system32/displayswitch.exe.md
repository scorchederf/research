---
created: 2026-11-29
fullpath: 'C:\Windows\System32\DisplaySwitch.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - display
aliases:
  - DisplaySwitch.exe
  - Win+P
url:
  - https://learn.microsoft.com/answers/a/12327671
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/high-dpi-projection-and-multi-monitor-configurations?view=windows-11
---

**fullpath**:C:\Windows\System32\DisplaySwitch.exe

# description

DisplaySwitch.exe is the built-in Windows tool for switching between general display (projection) modes. It is the command-line counterpart of the **Win+P** projection menu, whose modes are **PC screen only**, **Duplicate**, **Extend** and **Second screen only**. It does not give granular control over individual monitors or audio routing.

## simple description

> ### 2026-11-29 Claude said
> DisplaySwitch.exe changes how Windows uses multiple monitors or a projector: laptop screen only, mirror, extend, or external screen only. It is what runs behind the Windows+P shortcut. Users and scripts can also run it directly with a switch to set a mode, for example before a presentation. It is a small, signed Windows binary that is normally harmless.
>
> **SOC NOTE**: It has little direct security value, but it does show up in LOLBAS-style abuse lists. Like many System32 binaries, it could be a target for DLL search-order hijacking or masquerading (T1574.001, T1036). Running it from outside System32, or with unexpected child processes or network activity, is suspicious. Normal runs are user-initiated with explorer.exe as the parent.
>

# purpose

Learn (Microsoft Q&A) says DisplaySwitch.exe only supports switching between general display modes: internal, external, clone and extend. Duplicate mode presents the same content on the laptop display and the projector. Extend mode treats the projector as a separate display, with each display getting its own scale factor.

# typical use cases

| usage | description |
| --- | --- |
| `DisplaySwitch.exe /extend` | Switch to extended desktop across displays. |
| `DisplaySwitch.exe /clone` | Duplicate the same content on all displays. |

# options

| option | description |
| --- | --- |
| `/internal` | Use the internal (PC) screen only. |
| `/clone` | Duplicate the display on the internal and external screens. |
| `/extend` | Extend the desktop across displays. |
| `/external` | Use the external (second) screen only. |
