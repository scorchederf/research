---
created: 2026-11-29
fullpath: 'C:\Windows\SoftwareDistribution\Download'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - windows-update
aliases:
  - Download
  - SoftwareDistribution\Download
url:
  - https://learn.microsoft.com/troubleshoot/windows-client/installing-updates-features-roles/additional-resources-for-windows-update
  - https://learn.microsoft.com/troubleshoot/windows-client/installing-updates-features-roles/common-windows-update-errors
  - https://learn.microsoft.com/troubleshoot/windows-client/installing-updates-features-roles/troubleshoot-windows-update-error-0x80070570
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-windows-update-azure-vm
---

**fullpath**:C:\Windows\SoftwareDistribution\Download

# description

`%windir%\SoftwareDistribution\Download` is where the Windows Update client stores downloaded update files before installation. It is part of the `SoftwareDistribution` folder, which also contains the `DataStore` and the agent's state files. Related components are the Windows Update service (`wuauserv`), BITS, the Cryptographic service and `%windir%\System32\catroot2`.

## simple description

> ### 2026-11-29 Claude said
> This folder is Windows Update's download cache. Update packages (CAB/PSF/ESD files and express payloads) land here before being installed, then are cleaned up over time. It can grow large, and deleting or renaming it is a standard fix for stuck updates. Its contents are recreated automatically.
>
> **SOC NOTE**: Writable only by SYSTEM/TrustedInstaller, so user-dropped executables here are suspicious. Attackers have hidden tools in update folders and abused BITS jobs that download into similar locations (T1197, T1036). File timestamps help establish when updates were downloaded, and a cleared folder plus stopped `wuauserv` can indicate attempts to block patching.
>

# purpose

Downloaded update files are kept here until installed. Corrupted, truncated or partial files in this folder (for example from an interrupted download, or antivirus interfering with extraction) can cause errors such as `0x80070570` (ERROR_FILE_OR_DIRECTORY_CORRUPTED) or `0x80242006` (WU_E_UH_INVALIDMETADATA). The documented mitigation is to stop `bits`, `wuauserv` and `cryptsvc`, rename `%Systemroot%\SoftwareDistribution\Download` (and `DataStore`, `catroot2`) to `*.bak`, then restart the services so Windows downloads updates again. The Azure VM Windows Update Reset Tool automates renaming the `SoftwareDistribution` and `catroot2` folders.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
