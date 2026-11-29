---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-BitLocker%4BitLocker Management.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - bitlocker
aliases:
  - Microsoft-Windows-BitLocker%4BitLocker Management.evtx
  - BitLocker-API Management
  - Microsoft-Windows-BitLocker-API/Management
url:
  - https://learn.microsoft.com/troubleshoot/mem/intune/device-protection/troubleshoot-bitlocker-policies
  - https://learn.microsoft.com/troubleshoot/windows-client/windows-security/bitlocker-issues-troubleshooting
  - https://learn.microsoft.com/windows-hardware/test/hlk/testref/954cf796-a640-4134-b742-eaf0ed2663ff
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-BitLocker%4BitLocker Management.evtx

# description

Event log file for the BitLocker-API Management channel (Event Viewer: Applications and Services Logs > Microsoft > Windows > BitLocker-API > Management). Microsoft Learn calls it the main event log for BitLocker. It is built into Windows; related logs are BitLocker-API Operational, BitLocker-DrivePreparationTool and the DeviceManagement-Enterprise-Diagnostics-Provider Admin log for Intune policy processing.

## simple description

> ### 2026-11-29 Claude said
> This log records BitLocker management activity on the machine: encryption starting and finishing, key protectors being added or removed, recovery keys being backed up to Active Directory or Entra ID, and reasons encryption or Secure Boot integrity validation could not be used. It is the first place to look when BitLocker policy from Intune or Group Policy fails to apply.
>
> **SOC NOTE**: Shows recovery-key backup success/failure (useful when keys are missing), protector removal or BitLocker being suspended/disabled (defense evasion), and attackers abusing BitLocker itself to encrypt drives for ransom (T1486, e.g. manage-bde abuse). Check for unexpected protector changes or new encryption on data drives during an incident.

# purpose

Records BitLocker management and policy enforcement events. Learn notes that errors are logged here when hardware or software prerequisites for a policy are missing, such as a TPM or Windows Recovery Environment (for example "Failed to enable Silent Encryption"), and that it explains why BitLocker cannot use Secure Boot (PCR 7) for integrity validation and why BitLocker recovery was triggered. Learn recommends `wevtutil.exe` or `Get-WinEvent` to filter and export BitLocker logs.
