---
created: 2026-11-29
fullpath: 'C:\Windows\NTDS\edb.chk'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - active-directory
  - ese
aliases:
  - edb.chk
  - checkpoint file
url:
  - https://learn.microsoft.com/windows/win32/extensible-storage-engine/extensible-storage-engine-files
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/ad-database-offline-defragmentation
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/0xc00002e1-error-start-domain-controller
---

**fullpath**:C:\Windows\NTDS\edb.chk

# description

The Extensible Storage Engine (ESE) checkpoint file for the Active Directory Domain Services database on a domain controller. It sits in the NTDS folder alongside Ntds.dit, the edb*.log transaction logs and the reserved log files. Ntdsutil and Esentutl are the related tools for managing these files.

## simple description

> ### 2026-11-29 Claude said
> Active Directory stores its data in an ESE database (ntds.dit) and writes every change to transaction logs first. edb.chk is a small bookmark file that records how far in those logs the changes have already been written into ntds.dit. After a crash, Windows uses it to know which log entries still need to be replayed. It exists only on domain controllers (or AD LDS instances in their own folder).
>
> **SOC NOTE**: Not sensitive by itself, but it lives next to ntds.dit, the crown-jewel credential store. Attackers stealing ntds.dit (MITRE T1003.003 OS Credential Dumping: NTDS) via ntdsutil "ifm", vssadmin/diskshadow shadow copies or esentutl copy often grab the whole NTDS folder; access to edb.chk/edb*.log by unusual processes or copies of the folder in temp locations is a strong indicator. Its timestamps also reflect database activity for timelines.
>

# purpose

Per Learn, the checkpoint file stores the checkpoint for a transaction log file sequence (named <base>.chk, here edb.chk, or <base>.jcp depending on JET_paramLegacyFileNames; location given by JET_paramSystemPath). Database operations are written to the log files first and later to the database file, not necessarily in order; the checkpoint marks the point in the log stream before which all operations are already in the database file, so only logs after the checkpoint are needed for soft recovery to bring the database to a clean state. During an offline defragmentation of the AD database with Ntdsutil, the log files are deleted and the compacted Ntds.dit copied back, but Learn notes you do not have to delete the Edb.chk file. `ntdsutil files info` lists the database, log and working directories, which are also stored in `HKLM\System\CurrentControlSet\Services\NTDS\Parameters`.
