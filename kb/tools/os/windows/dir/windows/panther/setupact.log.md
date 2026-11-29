---
created: 2026-11-29
fullpath: 'C:\Windows\Panther\setupact.log'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - log
  - setup
aliases:
  - setupact.log
  - Setupact.log
url:
  - https://learn.microsoft.com/troubleshoot/windows-client/setup-upgrade-and-drivers/windows-setup-log-file-locations
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/deployment-troubleshooting-and-log-files
  - https://learn.microsoft.com/windows/deployment/upgrade/log-files
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-log-files-and-event-logs
---

**fullpath**:C:\Windows\Panther\setupact.log

# description

Primary Windows Setup action log written to %WINDIR%\Panther after disk configuration. Produced by Windows Setup during installation, upgrade and OOBE; companion logs include setuperr.log, miglog.xml and setupapi.dev.log.

## simple description

> ### 2026-11-29 Claude said
> This text log records what Windows Setup did while installing or upgrading Windows: each phase, component, driver and migration step. The copy in C:\Windows\Panther covers the online configuration phase and post-upgrade actions. Other copies exist in $Windows.~BT and X:\Windows\panther for earlier phases. It is the first place admins look when an install or feature update fails.
>
> **SOC NOTE**: Provides timestamps for OS installation and feature upgrades, useful for timeline anchoring and explaining sudden mass file timestamp changes. Panther folder may also contain unattend.xml files that can hold plaintext or base64 credentials (MITRE ATT&CK T1552.001 Credentials in Files).
>

# purpose

Learn describes Setupact.log as the primary log file for most errors that occur during Windows installation, containing information about setup actions. The %windir%\Panther copy is used for Setup (OOBE), LogonUI and OEM First Run, the online configuration phase, and post-upgrade (after OOBE) issues. Errors are summarized in setuperr.log in the same folder.


