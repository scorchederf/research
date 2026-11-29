---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/directory
  - forensics/jumplist
aliases:
  - AutomaticDestinations
  - Jump Lists
url:
  - https://learn.microsoft.com/answers/a/1989869
  - https://learn.microsoft.com/answers/a/12880989
  - https://learn.microsoft.com/answers/a/12503162
  - https://learn.microsoft.com/windows/win32/shell/taskbar-extensions
  - https://learn.microsoft.com/windows/win32/api/shlobj_core/nf-shlobj_core-shaddtorecentdocs
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Windows\Recent\AutomaticDestinations

# description

Per-user folder that holds the `.automaticDestinations-ms` files backing the Windows Jump Lists' automatic **Recent** and **Frequent** destination lists. It is part of the Windows shell, alongside the `CustomDestinations` folder used for custom Jump List categories. Applications populate these lists through `SHAddToRecentDocs` and manage them with `IApplicationDestinations`.

## simple description

> ### 2026-11-29 Claude said
> AutomaticDestinations stores the Jump List data Windows shows when you right-click a program on the taskbar or Start menu (recently or frequently opened files and folders). Each file is named after an application ID hash and contains a list of items that app opened, with paths, timestamps and volume information. Windows maintains these automatically when users open files through Explorer or the common file dialogs.
>
> **SOC NOTE**: Excellent evidence of file and folder access (including on removable media and network shares) that survives deletion of the target files; supports investigation of T1083/T1005 and data staging. Attackers may clear it as anti-forensics (T1070.004); missing or freshly emptied files are suspicious.
>

# purpose

Windows manages the automatic Recent and Frequent destination lists shown in an application's Jump List. Calls to `SHAddToRecentDocs` (made automatically when a user opens a file from Windows Explorer or the common file dialog) update the Recent and Frequent lists for the associated application's Jump List. Deleting the files in this folder clears the recent items for all applications; they are re-added as the applications are used.

# common files found

| file | description |
| --- | --- |
| `*.automaticDestinations-ms` | Automatic (Recent/Frequent) Jump List data for an application; deleting them clears recent items in Jump Lists. |

