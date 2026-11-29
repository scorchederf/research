---
created: 2026-11-29
fullpath: 'C:\ProgramData\USOShared\Logs'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - windows-update
  - logs
aliases:
  - "Logs"
  - "USOShared Logs"
  - "Update Session Orchestrator logs"
url:
  - https://learn.microsoft.com/windows/deployment/update/windows-update-logs
  - https://learn.microsoft.com/windows/deployment/update/windows-update-overview
---

**fullpath**:C:\ProgramData\USOShared\Logs

# description

Log folder of the Update Orchestrator / Update Session Orchestrator (USO), the Windows component that orchestrates the sequence of downloading and installing update types (feature and security updates, drivers, Defender definitions) from Windows Update. Its logs are Event Tracing for Windows (.etl) files. Related logs are `windowsupdate.log` (produced with `Get-WindowsUpdateLog`) and `CBS.log`.

## simple description

> ### 2026-11-29 Claude said
> This folder holds diagnostic trace files written by the Windows Update Orchestrator, the service that decides when updates are scanned, downloaded, installed and when the PC restarts. The files are binary ETL traces, not plain text. Administrators use them to troubleshoot stuck updates or missing restart prompts. The folder exists on Windows 10 and later.
>
> **SOC NOTE**: Useful to show patch state and timing (for example, whether a vulnerable host had installed or deferred an update) and to explain reboots. Attackers rarely write here, so unexpected executables or scripts in USOShared are suspicious; the folder name has been abused for masquerading (T1036.005). Tampering with update logs or the UsoSvc service can indicate defense evasion (T1562).
>

# purpose

Stores the ETL logs of the Update Orchestrator Service. Learn says to use them when updates are available but download isn't triggered, when updates are downloaded but installation isn't triggered, when updates are installed but reboot isn't triggered, and to check whether an update notification was triggered.

# common files found

| file | description |
| --- | --- |
| `UpdateSessionOrchestration.etl` | Events from the Update Orchestrator Service for the download/install/reboot sequence. |
| `NotificationUxBroker.etl` | Events from NotificationUxBroker.exe, which triggers update notification toasts or banners. |
