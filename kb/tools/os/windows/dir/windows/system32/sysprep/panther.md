---
created: 2026-11-29
fullpath: 'C:\Windows\System32\sysprep\Panther'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - sysprep
  - logs
aliases:
  - Panther
  - Sysprep Panther
url:
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/sysprep-process-overview?view=windows-11
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/windows-setup-log-files-and-event-logs
  - https://learn.microsoft.com/troubleshoot/windows-client/setup-upgrade-and-drivers/fatal-error-occurred-sysprep-machine
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/sysprep--generalize--a-windows-installation?view=windows-11
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/iaas-logs
---

**fullpath**:C:\Windows\System32\sysprep\Panther

# description

Log directory used by the System Preparation (Sysprep) tool, which ships with Windows in `%WINDIR%\System32\Sysprep`. Because the generalize configuration pass deletes certain Windows Setup log files, Sysprep logs generalize actions here, outside the standard Windows Setup log location `%WINDIR%\Panther`. Related locations are `%WINDIR%\Panther` (specialize) and `%WINDIR%\Panther\Unattendgc` (OOBE).

## simple description

> ### 2026-11-29 Claude said
> This folder holds the log files that Sysprep writes when an administrator prepares a Windows installation for imaging or cloning. The main file is setupact.log, with setuperr.log listing errors. Sysprep clears setupact.log each time it runs, so only the most recent run is kept. You normally only see activity here on build machines, golden images or freshly deployed VMs.
>
> **SOC NOTE**: Timestamps in setupact.log show when Sysprep last ran, which helps date when an image was generalized or a VM template was built. Unexpected Sysprep activity on a production host is unusual and worth checking. Sysprep has also been abused for UAC bypass via DLL hijacking (MITRE ATT&CK T1548.002, T1574.001), so look for unexpected DLLs in the Sysprep folder.
>

# purpose

Learn lists `%WINDIR%\System32\Sysprep\Panther` as the location of Sysprep logs, specifically for the **generalize** pass. Errors such as apps installed for a user but not provisioned for all users appear in these logs when `Sysprep /generalize` fails. When Sysprep runs it clears `%windir%\system32\sysprep\panther\setupact.log`, so Microsoft recommends saving the contents of `%Windir%\Panther` and `%Windir%\System32\Sysprep\Panther` (including subfolders) before re-running Sysprep.

# common files found

| file | description |
| --- | --- |
| `setupact.log` | Main Sysprep log file; cleared each time Sysprep runs. |
| `setuperr.log` | Sysprep error log (listed in the Azure IaaS VM log collection). |
| `IE\setupact.log` | Internet Explorer Sysprep action log (listed in the Azure IaaS VM log collection). |
| `IE\setuperr.log` | Internet Explorer Sysprep error log (listed in the Azure IaaS VM log collection). |
