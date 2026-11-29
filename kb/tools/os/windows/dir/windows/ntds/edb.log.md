---
created: 2026-11-29
fullpath: 'C:\Windows\NTDS\edb.log'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - active-directory
aliases:
  - edb.log
  - ESE transaction log
url:
  - https://learn.microsoft.com/windows/win32/extensible-storage-engine/extensible-storage-engine-files
  - https://learn.microsoft.com/windows/win32/extensible-storage-engine/transaction-log-parameters
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/0xc00002e1-error-start-domain-controller
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/use-ntdsutil-manage-ad-files
---

**fullpath**:C:\Windows\NTDS\edb.log

# description

edb.log is the current Extensible Storage Engine (ESE) transaction log file of the Active Directory database (Ntds.dit) on a domain controller, stored by default in C:\Windows\NTDS alongside Ntds.dit, edb.chk, older edb0000n.log generations and reserve logs. Related tools are Ntdsutil.exe (`files info`, `files recover`) and Esentutl.exe. The log location is recorded in `HKLM\System\CurrentControlSet\Services\NTDS\Parameters` (Database Log files path).

## simple description

> ### 2026-11-29 Claude said
> edb.log is the active transaction log of the Active Directory database on a domain controller. Every change to AD (new users, password changes, group edits) is first written to this log and then committed to ntds.dit. When the log fills up it is renamed to a numbered file (edb00001.log, etc.) and a new edb.log is started. It is a binary file, not a text log, and should never be edited or deleted by hand.
>
> **SOC NOTE**: Attackers who steal ntds.dit to extract password hashes (MITRE ATT&CK T1003.003 NTDS) often copy the NTDS folder including edb.log via Volume Shadow Copy, ntdsutil "ifm", or esentutl; the logs let the stolen database be brought to a consistent state offline. Watch for vssadmin/ntdsutil/esentutl usage against C:\Windows\NTDS and file access to this folder by unusual processes.

# purpose

- ESE writes database operations to the transaction log first; the data is written to the database file later. After an unexpected termination, the operations are still in the logs and incomplete transactions can be rolled back (soft recovery).
- `<base>.log` (edb.log) is always the log file currently in use. When it fills, it is renamed to `<base><generation-number>.log` (hexadecimal generation, e.g. edb00001.log) and a new log is started; a temporary `edbtmp.log` is prepared in the background.
- Reserve log files (res1.log/res2.log, or `<base>RESXXXXX.jrs` on Windows Vista and later) reserve space for a clean shutdown when the disk is full.
- Transaction logs are binary despite the .log extension and should almost never be manually manipulated, renamed, moved or deleted, because data corruption can result. They are truncated by full backups or by circular logging.
- If the engine is not active, the generation of edb.log can be identified with `esentutl.exe -ml edb.log`. Ntdsutil `files info` shows the log directory and files (e.g. edb.log, edb00001.log, res1.log, res2.log, temp.edb).
- Soft recovery can be run manually with `esentutl /r`; Ntdsutil `files recover` replays the logs into Ntds.dit.
