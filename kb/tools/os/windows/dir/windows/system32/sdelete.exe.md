---
created: 2026-11-29
fullpath: 'C:\Windows\System32\sdelete.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - sysinternals
  - anti-forensics
aliases:
  - sdelete.exe
  - SDelete
  - Secure Delete
url:
  - https://learn.microsoft.com/sysinternals/downloads/sdelete
---

**fullpath**:C:\Windows\System32\sdelete.exe

# description

SDelete (Secure Delete) is a Sysinternals command-line utility by Mark Russinovich that securely deletes files and directories and cleans free space on logical or physical disks. It is not part of Windows. It is downloaded from Sysinternals, so its presence in System32 means someone copied it there. It implements the DOD 5220.22-M clearing and sanitizing standard.

## simple description

> ### 2026-11-29 Claude said
> SDelete overwrites files before deleting them so they cannot be recovered with undelete or forensic tools. It can also wipe the free space on a drive so that previously deleted files are gone too. Admins use it to sanitize disks or to zero free space when shrinking virtual disks. It is a legitimate Microsoft Sysinternals tool, but it is not installed with Windows.
>
> **SOC NOTE**: SDelete is a well-known anti-forensics and impact tool: file deletion (T1070.004) and data destruction (T1485). Ransomware and intrusion operators have used it to wipe tools, logs or victim data. Its rename pattern (a file renamed 26 times as AAA.AAA, BBB.BBB and so on) leaves a distinctive trail in the USN journal ($J) and $LogFile. Watch for the Sysinternals EULA key `HKCU\Software\Sysinternals\SDelete` (EulaAccepted), Prefetch entries and process creation events (4688 / Sysmon 1) with -p, -z or -c switches.
>

# purpose

SDelete securely deletes existing files and erases file data in unallocated portions of a disk, including files that were already deleted or encrypted with EFS. For compressed, encrypted and sparse files it uses the defragmentation API to find the clusters and overwrites them through raw disk access. To clean free space it allocates the largest possible file and overwrites it, and it fills free MFT records. It overwrites file names by renaming the file 26 times, but it does not securely delete file names in free disk space. It runs on Windows 10 and later, Windows Server 2012 and later, and Nano Server 2016 and later.

# typical use cases

| usage | description |
| --- | --- |
| `sdelete -p 3 -s C:\temp\secret` | Securely delete a directory recursively with three overwrite passes. |
| `sdelete -c D:` | Clean free space on drive D:. |
| `sdelete -z C:` | Zero free space (good for virtual disk optimization). |
| `sdelete -z 1` | Zero physical disk 1 (the disk must not have any volumes). |

# options

| option | description |
| --- | --- |
| `-c` | Clean free space. |
| `-f` | Force arguments containing only letters to be treated as a file/directory rather than a disk. Not required if the argument contains path separators or extensions. |
| `-p` | Number of overwrite passes (default is 1). |
| `-q` | Quiet mode. |
| `-r` | Remove Read-Only attribute. |
| `-s` | Recurse subdirectories. |
| `-z` | Zero free space (good for virtual disk optimization). |
| `-nobanner` | Do not display the startup banner and copyright message. |
