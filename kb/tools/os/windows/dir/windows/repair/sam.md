---
created: 2026-11-29
fullpath: 'C:\Windows\repair\SAM'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - registry-hive
  - credentials
  - legacy
aliases:
  - SAM
  - repair\SAM
url: []
---

**fullpath**:C:\Windows\repair\SAM

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is a legacy backup copy of the SAM registry hive, the database that stores local user accounts and their password hashes. Older Windows versions (NT, 2000, XP, Server 2003) created it in C:\Windows\repair during setup or when running rdisk/NTBackup, so the system could be repaired later. Modern Windows no longer uses this folder; equivalent backups are in C:\Windows\System32\config\RegBack or Volume Shadow Copies.
>
> **SOC NOTE**: Unlike the live SAM, this copy is not locked by the OS, so on old systems anyone able to read it (together with the SYSTEM hive for the boot key) can extract local NTLM hashes offline (MITRE T1003.002 Security Account Manager). It is a well-known target in path-traversal and file-read exploits. Any access to it, or its presence on a modern host, warrants review; also check for copies of SAM/SYSTEM in temp or staging folders.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
