---
created: 2026-11-29
fullpath: 'C:\Users\<user>\NTUSER.DAT'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - hive
  - profile
  - file
aliases:
  - 'NTUSER.DAT'
  - 'Ntuser.dat'
  - 'NTuser.man'
url:
  - https://learn.microsoft.com/windows/win32/shell/about-user-profiles
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
  - https://learn.microsoft.com/windows/win32/shell/mandatory-user-profiles
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/customize-the-default-user-profile-by-using-copyprofile?view=windows-11
---

**fullpath**:C:\Users\<user>\NTUSER.DAT

# description

NTUSER.DAT is the registry hive file of a Windows user profile. The system loads it at user logon and maps it to `HKEY_CURRENT_USER`; its supporting transaction log is `Ntuser.dat.log`. The Default user profile's copy (`C:\Users\Default\NTUSER.DAT`) can be loaded in Registry Editor with **Load Hive** to customize new profiles.

## simple description

> ### 2026-11-29 Claude said
> NTUSER.DAT is a hidden file in each user's profile folder that holds that user's part of the registry (HKEY_CURRENT_USER). It stores personal settings, app preferences, recently used files and per-user autostart entries. Windows locks the file while the user is logged on and writes changes back to it.
>
> **SOC NOTE**: A key forensic artifact: UserAssist, RecentDocs, RunMRU, TypedPaths, ShellBags, MountPoints2 and Office MRUs live here, and per-user persistence (HKCU Run/RunOnce, T1547.001) is stored in it. Collect it with its .LOG1/.LOG2 files and parse offline (e.g. Registry Explorer, RegRipper). Copying hives of other users can also be credential/data theft prep.
>

# purpose

The registry hive maintains the user's registry-based preferences and configuration and is one of two elements of a user profile (the other being the profile folders). Renaming NTuser.dat to NTuser.man makes a profile a read-only mandatory profile.
