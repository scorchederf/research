---
created: 2026-11-29
fullpath: 'C:\Windows\System32\hh.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
aliases:
  - hh.exe
  - HTML Help Executable
url:
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-help
  - https://learn.microsoft.com/office/vba/language/reference/user-interface-help/unable-to-display-help
  - https://learn.microsoft.com/windows/win32/api/htmlhelp/nf-htmlhelp-htmlhelpa
  - https://learn.microsoft.com/security-updates/securitybulletins/2002/ms02-055
  - https://learn.microsoft.com/troubleshoot/windows-client/shell-experience/dot-chm-file-not-render-properly
---

**fullpath**:C:\Windows\System32\hh.exe

# description

hh.exe is the HTML Help Executable of Microsoft HTML Help, which displays compiled HTML Help (.chm) files; applications that use HTMLHelp require HH.exe to be present on the path to view Help. It is part of Windows and works with the HTML Help API (htmlhelp.h, hhctrl.ocx). Related: HTML Help Workshop, which produces .chm files.

## simple description

> ### 2026-11-29 Claude said
> hh.exe is the built-in Windows viewer for .chm help files. Double-clicking a .chm file launches hh.exe, which renders the HTML pages inside the file using Internet Explorer components. It is old technology but still ships with every Windows version. It can also open help from URLs and has a hidden option to extract (decompile) a .chm.
>
> **SOC NOTE**: Malicious .chm files are a common phishing payload (MITRE ATT&CK T1218.001 Compiled HTML File): embedded scripts/ActiveX shortcuts make hh.exe spawn cmd, PowerShell or mshta. Alert on hh.exe child processes, hh.exe opening .chm from Downloads/Temp/email attachments, or hh.exe making network connections. Mark-of-the-Web blocks content in downloaded .chm files.

# purpose

- Displays compiled HTML Help files. A .chm file contains help pages and can contain shortcuts that link to and execute code (MS02-055).
- Help files downloaded from untrusted sources carry a Zone Identifier from the Attachment Manager and may show "Navigation to the webpage was canceled" until unblocked.
- The policy "Turn off Data Execution Prevention for HTML Help Executible" (`DisableHHDEP`, `Software\Policies\Microsoft\Windows\System`) can exclude HTML Help Executable from software-enforced DEP; by default DEP is on for it.

# typical use cases

| usage | description |
| --- | --- |
| `hh.exe C:\Help.chm` | Open a compiled HTML Help file in the HTML Help Viewer. |

# options

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
