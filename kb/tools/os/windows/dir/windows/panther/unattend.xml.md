---
created: 2026-11-29
fullpath: 'C:\Windows\Panther\Unattend.xml'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - setup
aliases:
  - 'Unattend.xml'
  - 'answer file'
  - 'Unattend file'
url:
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-automation-overview?view=windows-11
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/update-windows-settings-and-scripts-create-your-own-answer-file-sxs?view=windows-11
  - https://learn.microsoft.com/windows-hardware/customize/desktop/wsim/answer-files-overview
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/use-answer-files-with-sysprep?view=windows-11
---

**fullpath**:C:\Windows\Panther\Unattend.xml

# description

The answer file cached by Windows Setup in `%WINDIR%\Panther`. Answer files are XML files authored with Windows System Image Manager (Windows SIM) and used by Windows Setup and Sysprep to automate installation.

## simple description

> ### 2026-11-29 Claude said
> Unattend.xml is the automation file that tells Windows Setup how to install and configure Windows without someone clicking through screens. Setup copies (caches) the answer file used during installation into C:\Windows\Panther so it can continue applying settings after reboots. It can contain user accounts, product keys, domain join details and commands to run. Admins often forget it remains on disk after deployment.
>
> **SOC NOTE**: High-value credential source: may contain plaintext or base64 local administrator/AutoLogon or domain join passwords (ATT&CK T1552.001 Credentials In Files); attackers and tools like PowerUp search for it during privilege escalation. Also check Panther\Unattend, Sysprep\unattend.xml and setupact.log.
>

# purpose

Learn: Windows Setup searches implicit locations for answer files at the start of each configuration pass. After the Windows installation is extracted to disk, the answer file is cached to `%WINDIR%\panther`, and Setup uses it in later stages (search order 3). It is annotated by Setup to mark processed passes and must not be used, modified or reused. Setup removes sensitive data at the end of each pass, but Learn warns the cached file persists and must be deleted before delivery because it may hold domain passwords or product keys; `Setupcomplete.cmd` can delete it. Copying an answer file into `\Windows\Panther` named unattend.xml in an image makes Setup process it when the image is applied.


