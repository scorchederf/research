---
created: 2026-11-29
fullpath: 'C:\unattend.xml'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - setup
  - answer-file
aliases:
  - unattend.xml
  - Unattend.xml
  - answer file
url:
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-automation-overview?view=windows-11
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/update-windows-settings-and-scripts-create-your-own-answer-file-sxs?view=windows-11
  - https://learn.microsoft.com/windows-hardware/customize/desktop/wsim/answer-files-overview
---

**fullpath**:C:\unattend.xml

# description

An answer file (Unattend.xml) at the root of the system drive. Answer files are XML files containing setting definitions and values used during Windows Setup, such as disk partitioning, the image to install, the product key, user accounts and display settings. They are authored with Windows System Image Manager (Windows SIM) from the Windows ADK, and %SYSTEMDRIVE% is one of the implicit locations Windows Setup searches.

## simple description

> ### 2026-11-29 Claude said
> unattend.xml is a configuration file used to install or set up Windows automatically without someone clicking through the setup screens. It can create local accounts, set the administrator password, join a domain, set the product key and run commands. Imaging and deployment tools often leave a copy behind. Finding one at C:\ means it was either used for setup or left over from deployment.
>
> **SOC NOTE**: High-value credential artifact: answer files often contain local admin or domain-join passwords (plain text or only Base64 "obfuscated" in AutoLogon/AdministratorPassword/LocalAccount sections). Attackers search for them after initial access (MITRE T1552.001 Unsecured Credentials: Credentials In Files; tools like PowerUp, Seatbelt, winPEAS check C:\unattend.xml, %WINDIR%\Panther\Unattend.xml and Sysprep folders). Also check RunSynchronous/FirstLogonCommands for persistence. Treat any credentials found as compromised.
>

# purpose

Windows Setup searches for answer files at the start of each configuration pass and uses the one with highest precedence. Search order: (1) registry `HKLM\System\Setup\UnattendFile`, (2) %WINDIR%\Panther\Unattend, (3) %WINDIR%\Panther (cache), (4) removable read/write media root (Autounattend.xml), (5) removable read-only media root (Autounattend.xml), (6) \Sources in the distribution for windowsPE/offlineServicing, otherwise %WINDIR%\System32\Sysprep (Unattend.xml), (7) %SYSTEMDRIVE% (Unattend.xml or Autounattend.xml) - which is this path, (8) root of the drive Setup runs from. An answer file can also be passed with `setup.exe /unattend:` or `sysprep /unattend:`. Valid answer files are cached to $Windows.~BT\Sources\Panther and then %WINDIR%\panther and annotated as passes are processed. Learn warns that answer files can contain domain passwords, product keys and other sensitive data; Setup clears sensitive data in the cached copy at the end of each pass, but cached or embedded files should be deleted (for example from Setupcomplete.cmd) before delivering a computer.
