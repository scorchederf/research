---
created: 2026-11-29
fullpath: 'C:\$Recycle.Bin'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - recycle-bin
  - windows
aliases:
  - "$Recycle.Bin"
  - "Recycle Bin"
url:
  - https://learn.microsoft.com/troubleshoot/windows-client/shell-experience/recycle-bin-corrupted
  - https://learn.microsoft.com/security-updates/securitybulletins/2000/ms00-007
  - https://learn.microsoft.com/windows/win32/shell/knownfolderid
  - https://learn.microsoft.com/windows/win32/shell/datascenarios
---

**fullpath**:C:\$Recycle.Bin

# description

`$Recycle.Bin` is the hidden folder at the root of each volume that backs the Windows Recycle Bin. The shell exposes it as the virtual Recycle Bin folder (`FOLDERID_RecycleBinFolder`, CSIDL_BITBUCKET), a repository for deleted files that can be recovered until the bin is emptied.

## simple description

> ### 2026-11-29 Claude said
> When a user deletes a file in Explorer, Windows moves it into a hidden `$Recycle.Bin` folder on the same drive instead of erasing it. Each user gets a subfolder named after their SID. Inside, every deleted item becomes a pair: a `$R` file holding the content and a `$I` file holding the original path, size and deletion time.
>
> **SOC NOTE**: Strong forensic source for anti-forensics and data destruction (MITRE ATT&CK T1070.004 File Deletion): `$I` files prove what was deleted, from where and when, even after the content is gone. Attackers also hide payloads in this folder because users rarely look there; executables running from `$Recycle.Bin` are highly suspicious.
>

# purpose

Learn describes the Recycle Bin as a virtual folder used as a repository for files that are no longer needed; files can be recovered and returned to the file system as long as it has not been emptied. Each user's Recycle Bin maps to a folder whose name is based on the owner's SID, created the first time the user deletes a file, with the owner given sole permissions (MS00-007). A corrupted `$Recycle.bin` causes the error "The Recycle Bin on <Drive> is corrupted"; the fix is to run `RD <Drive>$Recycle.bin /s /q` from an elevated prompt and restart.

# common files found

| file | description |
| --- | --- |
| `<SID>` subfolders | Per-user Recycle Bin folder named after the owner's SID, created on first deletion. |
