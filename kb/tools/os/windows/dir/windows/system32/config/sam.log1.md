---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\SAM.LOG1'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - registry-hive
  - transaction-log
  - sam
aliases:
  - SAM.LOG1
  - Sam.log
url:
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:C:\Windows\System32\config\SAM.LOG1

# description

`SAM.LOG1` is a transaction log file for the `HKEY_LOCAL_MACHINE\SAM` registry hive, stored with the other hive supporting files in `%SystemRoot%\System32\Config`. Learn lists the SAM hive supporting files as `Sam`, `Sam.log` and `Sam.sav`, where `.log` files are transaction logs of changes to the keys and values in the hive.

## simple description

> ### 2026-11-29 Claude said
> SAM.LOG1 is a helper file for the SAM registry hive, which stores local user accounts and their password hashes. Windows writes pending changes to this log first and then applies them to the main SAM file, so the hive can be recovered after a crash. Modern Windows keeps two such logs, SAM.LOG1 and SAM.LOG2. The file is locked while Windows is running.
>
> **SOC NOTE**: Forensically important: recent account changes (new local users, password resets) may exist only in LOG1/LOG2 and not yet in SAM, so tools like Registry Explorer or regipy must replay ('dirty hive') the logs. Attackers dumping SAM (MITRE ATT&CK T1003.002) via `reg save`, shadow copies or raw NTFS reads may copy these files too; access from non-system processes is suspicious.
>

# purpose

Records changes to the SAM hive so that the hive can stay consistent. The SAM hive uses the standard registry file format, and most hive supporting files live in `%SystemRoot%\System32\Config` and are updated each time a user logs on.


