---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Windows Defender\Platform'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - defender
aliases:
  - Platform
  - %ProgramData%\Microsoft\Windows Defender\Platform
url:
  - https://learn.microsoft.com/defender-endpoint/command-line-arguments-microsoft-defender-antivirus
  - https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-updates
  - https://learn.microsoft.com/defender-endpoint/evaluate-mdav-using-gp
  - https://learn.microsoft.com/defender-endpoint/streamlined-device-connectivity-urls-gov
---

**fullpath**:C:\ProgramData\Microsoft\Windows Defender\Platform

# description

Folder holding versioned Microsoft Defender Antivirus platform binaries, one subfolder per antimalware platform version (for example 4.18.*), delivered by platform updates (KB4052623). It contains the latest MsMpEng.exe, MpCmdRun.exe and related components; the fallback location is %ProgramFiles%\Windows Defender.

## simple description

> ### 2026-11-29 Claude said
> When Microsoft Defender Antivirus updates its platform (the engine host and tools, not the signatures), the new version is installed into a subfolder here named after the version number. The newest subfolder is the one Defender actually runs from. That is why MsMpEng.exe and MpCmdRun.exe often run from this path rather than Program Files. Old version folders may remain after updates.
>
> **SOC NOTE**: Legitimate Defender processes should run from here or %ProgramFiles%\Windows Defender; a lookalike folder or unsigned binaries here indicate masquerading (MITRE ATT&CK T1036). MpCmdRun.exe from this path is a known LOLBin (-DownloadFile, T1105). Attackers may also tamper with or add exclusions (T1562.001).
>

# purpose

Learn documents that the latest MpCmdRun.exe is always in C:\ProgramData\Microsoft\Windows Defender\Platform\<antimalware platform version> when available, with %ProgramFiles%\Windows Defender as fallback. Defender for Endpoint exclusion lists name binaries in Platform\4.18.*\ such as MsMpEng.exe, NisSrv.exe, ConfigSecurityPolicy.exe, MpCopyAccelerator.exe, MpCmdRun.exe, MpDefenderCoreService.exe, mpextms.exe and DLP components. The installed version can be compared with Get-MpComputerStatus (AMProductVersion).

# common files found

| file | description |
| --- | --- |
| `<version>\MsMpEng.exe` | Antimalware service executable. |
| `<version>\NisSrv.exe` | Network Inspection Service. |
| `<version>\MpCmdRun.exe` | Defender command-line tool. |
| `<version>\ConfigSecurityPolicy.exe` | Security policy configuration component. |
| `<version>\MpCopyAccelerator.exe` | Defender platform component. |
| `<version>\MpDefenderCoreService.exe` | Defender core service. |
| `<version>\mpextms.exe` | Defender platform component. |
| `<version>\MpDlpService.exe`, `MpDlpCmd.exe`, `MipDlp.exe`, `DlpUserAgent.exe` | Endpoint DLP components. |

