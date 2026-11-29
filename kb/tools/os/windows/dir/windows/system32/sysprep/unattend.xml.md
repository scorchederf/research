---
created: 2026-11-29
fullpath: 'C:\Windows\System32\sysprep\unattend.xml'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - deployment
aliases:
  - unattend.xml
  - Unattend.xml
  - answer file
url:
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-automation-overview?view=windows-11
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/use-answer-files-with-sysprep?view=windows-11
  - https://learn.microsoft.com/windows-hardware/customize/desktop/wsim/answer-files-overview
---

**fullpath**:C:\Windows\System32\sysprep\unattend.xml

# description

Unattend.xml is an XML answer file containing setting definitions and values used during Windows Setup, such as disk partitioning, product key, user accounts and display settings. `%WINDIR%\System32\Sysprep` is one of the implicit answer file search locations used by Windows Setup and Sysprep; answer files are authored with Windows System Image Manager (Windows SIM).

## simple description

> ### 2026-11-29 Claude said
> unattend.xml is an "answer file" that tells Windows Setup or Sysprep how to configure a machine automatically, without anyone clicking through the setup screens. It can set the computer name, create accounts, join a domain, set the product key and run commands. Admins place it in the Sysprep folder when preparing a master image. Once deployment is finished it is often forgotten and left on disk.
>
> **SOC NOTE**: Answer files frequently contain local administrator or domain join passwords (plaintext or only base64 encoded); attackers search for them for credential access and privilege escalation (MITRE ATT&CK T1552.001 Credentials In Files). Check this path and `%WINDIR%\Panther\` for leftover files; `RunSynchronous` commands in the file can also run code during setup.
>

# purpose

Windows Setup searches for answer files at the beginning of each configuration pass. For passes other than windowsPE and offlineServicing, `%WINDIR%\System32\Sysprep` is search location 6, and the file name must be Unattend.xml. Higher-precedence locations (the `HKEY_LOCAL_MACHINE\System\Setup\UnattendFile` registry pointer, `%WINDIR%\Panther\Unattend`, and the cached file in `%WINDIR%\Panther`) win over this one, so a cached answer file containing the same pass is used instead; specify the file explicitly with `sysprep /unattend:<file_name>` to override. Answer files must contain settings for a valid configuration pass, or they are ignored. Because answer files persist on the computer, Learn warns about domain passwords, product keys and other sensitive data and recommends deleting cached answer files (for example from Setupcomplete.cmd) before delivering a computer.
