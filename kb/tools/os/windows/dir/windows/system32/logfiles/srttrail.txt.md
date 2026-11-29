---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\SrtTrail.txt'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - log
  - startup-repair
  - winre
aliases:
  - SrtTrail.txt
  - Startup Repair log
url:
  - https://learn.microsoft.com/troubleshoot/windows-client/performance/windows-boot-issues-troubleshooting
  - https://learn.microsoft.com/windows-hardware/test/hlk/user/troubleshooting-windows-hlk-client
---

**fullpath**:C:\Windows\System32\LogFiles\SrtTrail.txt

# description

`SrtTrail.txt` is the log file produced by the Windows Startup Repair tool in the Windows Recovery Environment (WinRE). Learn documents its location as `%windir%\System32\LogFiles\Srt\SrtTrail.txt` (inside an `Srt` subfolder). Related tools: WinRE, bootrec, bcdedit.

## simple description

> ### 2026-11-29 Claude said
> SrtTrail.txt is a plain-text log written by Startup Repair, the automatic fix-it tool that runs when Windows fails to boot. It lists the tests that were run, the root cause found (for example a corrupt boot-critical driver or missing disk) and the repairs attempted. Users usually see its path on the 'Startup Repair couldn't repair your PC' screen. It is normally located in the Srt subfolder of System32\LogFiles.
>
> **SOC NOTE**: Useful for timeline work after a crash or failed boot: it can name a corrupt or tampered boot-critical driver (e.g. a malicious or broken boot-start driver, MITRE ATT&CK T1542/T1014) and shows when WinRE ran. Repeated automatic repair loops can also follow destructive activity (T1490, T1561).
>

# purpose

When the computer detects a startup issue it starts Startup Repair, which runs diagnostics including analysing startup log files, and tries to fix the issue automatically. The tool generates this log to help you understand the startup issues and the repairs that were made; for example it may report `Boot critical file c:\windows\system32\drivers\msdmfilt.sys is corrupt`.


