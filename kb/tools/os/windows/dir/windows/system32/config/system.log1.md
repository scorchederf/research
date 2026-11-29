---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\SYSTEM.LOG1'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - registry
aliases:
  - SYSTEM.LOG1
  - System.log
url:
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:C:\Windows\System32\config\SYSTEM.LOG1

# description

SYSTEM.LOG1 is a transaction log file of the SYSTEM registry hive (`HKEY_LOCAL_MACHINE\System`, also backing `HKEY_CURRENT_CONFIG`), stored with the other hive supporting files in `%SystemRoot%\System32\Config`. Learn documents the `.log` extension as a transaction log of changes to keys and values in the hive; the numbered `.LOG1` form is not separately described.

## simple description

> ### 2026-11-29 Claude said
> SYSTEM.LOG1 is a journal file for the SYSTEM registry hive, which stores machine configuration such as services, drivers and boot settings. Windows writes changes to the log first and then flushes them into the main SYSTEM hive file, so the hive can be repaired after a crash. There is usually also a SYSTEM.LOG2; Windows alternates between them.
>
> **SOC NOTE**: Forensically important: recent registry changes (for example new services used for persistence, T1543.003) may exist only in the log and not yet in the main hive, so tools like Registry Explorer or RECmd should replay LOG1/LOG2 into the SYSTEM hive ("dirty hive") when copied offline. Attackers dumping hives (T1003.002) typically copy SYSTEM; the file is locked while Windows runs.
>

# purpose

Most hive supporting files are in `%SystemRoot%\System32\Config` and are updated each time a user logs on. Files with the `.log` extension hold a transaction log of changes to the keys and value entries in the hive. Supporting files for HKLM\System are System, System.alt, System.log and System.sav.
