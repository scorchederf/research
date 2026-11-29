---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\UsrClass.dat'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - hive
  - forensics
aliases:
  - UsrClass.dat
  - Usrclass.dat
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/user-profiles-and-logon/desktop-location-unavailable
  - https://learn.microsoft.com/windows/win32/sysinfo/hkey-classes-root-key
  - https://learn.microsoft.com/windows/win32/sysinfo/merged-view-of-hkey-classes-root
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\UsrClass.dat

# description

Per-user registry hive file in the user profile that Windows loads at logon alongside Ntuser.dat. Microsoft documents that profile loading fails if Ntuser.dat or Usrclass.dat is read-only or the user lacks permissions on them. Per-user class registrations live under `HKEY_CURRENT_USER\Software\Classes`, which Windows merges with `HKEY_LOCAL_MACHINE\Software\Classes` to form `HKEY_CLASSES_ROOT`.

## simple description

> ### 2026-11-29 Claude said
> UsrClass.dat is a registry hive file belonging to one user. When the user logs on, Windows loads it as `HKCU\Software\Classes` (also visible as `HKU\<SID>_Classes`). It holds per-user file associations, COM object registrations and shell settings. It also stores ShellBags (folder view settings) and other shell data that record which folders the user browsed.
>
> **SOC NOTE**: High forensic value: ShellBags in UsrClass.dat show folders opened by the user, including on removable media and network shares, even after deletion. Attackers abuse per-user COM registration here for COM hijacking persistence (T1546.015) and per-user file association changes (T1546.001), since no admin rights are needed. Collect it with its .LOG1/.LOG2 transaction logs and parse with registry tools; it is locked while the user is logged on.
>

# purpose

Holds the interactive user's class registration data. Per Learn, `HKEY_CURRENT_USER\Software\Classes` contains file name extension associations and COM class settings that apply only to the interactive user, and these user-specific settings take priority over the machine defaults in `HKEY_LOCAL_MACHINE\Software\Classes` in the merged `HKEY_CLASSES_ROOT` view. Update 3021674 (MS15-003) added access checks on Ntuser.dat and Usrclass.dat; if the file is read-only or permissions are wrong, the profile fails to load and Process Monitor shows ACCESS DENIED on CreateFile for the file. A hive is a group of keys, subkeys and values with supporting files loaded when a user logs in.
