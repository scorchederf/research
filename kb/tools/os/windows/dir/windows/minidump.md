---
created: 2026-11-29
fullpath: 'C:\Windows\Minidump'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - crash-dump
  - forensics
aliases:
  - Minidump
  - Small Dump Directory
  - '%SystemRoot%\Minidump'
url:
  - https://learn.microsoft.com/windows-hardware/drivers/debugger/small-memory-dump
  - https://learn.microsoft.com/troubleshoot/windows-server/performance/memory-dump-file-options
  - https://learn.microsoft.com/troubleshoot/windows-client/performance/configure-system-failure-and-recovery-options
  - https://learn.microsoft.com/troubleshoot/windows-client/performance/read-small-memory-dump-file
---

**fullpath**:C:\Windows\Minidump

# description

`%SystemRoot%\Minidump` is the default Small Dump Directory where Windows writes small memory dump files after a bug check (stop error). The location is set by the `MinidumpDir` value under `HKLM\System\CurrentControlSet\Control\CrashControl`. The dumps are analysed with the Windows debuggers (WinDbg/KD).

## simple description

> ### 2026-11-29 Claude said
> When Windows crashes with a blue screen, it can save a small snapshot of what was happening into this folder. Each crash gets its own file, named with the date. Support staff open these files in WinDbg to find which driver caused the crash. They are much smaller than a full memory dump.
>
> **SOC NOTE**: Repeated crashes can indicate a faulty or malicious kernel driver (e.g. BYOVD, rootkits, T1068/T1014); the loaded-driver list in a minidump can reveal unsigned or unusual drivers. Correlate with System Event ID 1001 (BugCheck) and 41 (Kernel-Power). Deletion of dumps may be anti-forensics (T1070.004).
>

# purpose

Holds the history of small memory dump files. Windows creates a new file each time the system stops unexpectedly (requires a paging file of at least 2 MB on the boot volume) and preserves earlier files. Each dump includes the stop message and parameters, the processor context (PRCB), process (EPROCESS) and thread (ETHREAD) information for the crash, the kernel-mode call stack, and the list of loaded drivers. Enable with `CrashDumpEnabled` = 3; change the folder with `wmic recoveros set MiniDumpDirectory = <folderpath>` or the `MinidumpDir` value.

# common files found

| file | description |
| --- | --- |
| `MiniMMDDYY-NN.dmp` | Small memory dump; the date is encoded in the name (e.g. `Mini022900-01.dmp` is the first dump on February 29, 2000). |
