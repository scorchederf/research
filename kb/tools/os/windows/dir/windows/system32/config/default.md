---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\DEFAULT'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - registry
  - hive
aliases:
  - DEFAULT
  - HKEY_USERS\.DEFAULT hive file
url:
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
  - https://learn.microsoft.com/troubleshoot/windows-server/performance/windows-registry-advanced-users
---

**fullpath**:C:\Windows\System32\config\DEFAULT

# description

The supporting file for the `HKEY_USERS\.DEFAULT` registry hive, stored with the other system hive files in `%SystemRoot%\System32\config`. Its companion files are Default.log (transaction log) and Default.sav (backup copy). It is part of the Windows registry; related hive files in the same folder are SAM, SECURITY, SOFTWARE and SYSTEM.

## simple description

> ### 2026-11-29 Claude said
> DEFAULT is the registry hive file loaded as HKEY_USERS\.DEFAULT. Despite its name it is not the template for new user profiles (that is C:\Users\Default\NTUSER.DAT); it holds the per-user settings used by the LocalSystem account and the logon screen before anyone signs in. Windows keeps it locked while running.
>
> **SOC NOTE**: Because it is effectively the SYSTEM account's HKCU, malware running as SYSTEM may write persistence such as Run keys or environment settings here (T1547.001), and screen saver or keyboard layout settings for the logon desktop live here. Collect it with the other config hives from a VSS snapshot or offline image and parse it with registry tools; check its .LOG1/.LOG2 files for uncommitted changes.

# purpose

Stores the data for the `HKEY_USERS\.DEFAULT` hive. Learn notes this hive still uses the standard (older) registry file format, like `HKEY_CURRENT_USER`, SAM and Security, and that hive files without an extension are a complete copy of the hive data, `.log` files are transaction logs and `.sav` files are backup copies.
