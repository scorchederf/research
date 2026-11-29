---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Logfiles\Srt'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - log
  - boot
  - winre
aliases:
  - Srt
  - Startup Repair log folder
  - SrtTrail.txt
url:
  - https://learn.microsoft.com/troubleshoot/windows-client/performance/windows-boot-issues-troubleshooting
  - https://learn.microsoft.com/windows-hardware/test/hlk/user/troubleshooting-windows-hlk-client
  - https://learn.microsoft.com/windows/win32/winprog64/file-system-redirector
---

**fullpath**:C:\Windows\System32\Logfiles\Srt

# description

The Srt folder holds the log written by the Startup Repair tool, which runs from the Windows Recovery Environment (WinRE) when Windows detects a startup problem. Startup Repair analyzes startup log files, diagnoses the cause and tries to fix it automatically, recording its findings in `SrtTrail.txt`. The `System32\LogFiles` tree is exempt from WOW64 file system redirection.

## simple description

> ### 2026-11-29 Claude said
> This folder belongs to Windows Startup Repair (SRT), the automatic repair tool in the recovery environment. When a PC fails to boot, Startup Repair runs a series of tests (boot sector, BCD, disk, system files, recent driver/update changes) and writes every test and its result to `SrtTrail.txt` here. Users usually meet it via the "Automatic Repair couldn't repair your PC" screen, which names this log file. The log lists the root cause it found, such as a corrupt boot-critical driver.
>
> **SOC NOTE**: `SrtTrail.txt` gives a timestamped record of boot failures and the file Windows blamed (for example "Boot critical file ... is corrupt"), which helps spot tampering with boot-critical drivers, bootkits, failed malicious driver installs or destructive/wiper activity (T1490 Inhibit System Recovery, T1542 Pre-OS Boot). Compare its timestamps with System event log boot and shutdown events.
>

# purpose

When Startup Repair runs, it generates a log file to help you understand the startup issues and the repairs that were made, at `%windir%\System32\LogFiles\Srt\Srttrail.txt`. The log records the root cause found, for example a boot-critical file such as `c:\windows\system32\drivers\msdmfilt.sys` reported as corrupt. Startup Repair is started automatically when the computer detects a startup issue, or manually from installation media via **Repair your computer** > **Troubleshoot** > **Advanced options** > **Startup Repair**.

# common files found

| file | description |
| --- | --- |
| `SrtTrail.txt` | Startup Repair log describing diagnostics run, the root cause found and repairs attempted. |
