---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Hyper-V-Worker-Admin.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - hyper-v
aliases:
  - Microsoft-Windows-Hyper-V-Worker-Admin.evtx
  - Hyper-V-Worker Admin
url:
  - https://learn.microsoft.com/windows-server/virtualization/hyper-v/manage/about-hyper-v-scheduler-type-selection
  - https://learn.microsoft.com/troubleshoot/windows-server/virtualization/troubleshoot-live-migration-issues
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Hyper-V-Worker-Admin.evtx

# description

Event log file for events written by the Hyper-V Worker Process (vmwp.exe), the per-VM user-mode process on a Hyper-V host. Microsoft Learn refers to these as "Hyper-V-Worker" events, for example the failure event "Failed to create partition: Insufficient system resources exist to complete the requested service. (0x800705AA)" logged on a live migration destination node. It ships with the Hyper-V role.

## simple description

> ### 2026-11-29 Claude said
> This is the Admin channel of the Hyper-V Worker provider on a Hyper-V host. Each running virtual machine has its own worker process (vmwp.exe), and that process logs here when a VM starts, stops, fails to start, saves, restores or hits configuration and device problems. Administrators use it to find out why a specific VM failed or behaved oddly. Events usually include the VM name and VM ID.
>
> **SOC NOTE**: Useful to build a timeline of VM power-state changes on a host, such as unexpected VM starts, shutdowns or attachment of new disks/ISOs, which can indicate attackers using rogue VMs to evade EDR (T1564.006 Run Virtual Instance) or ransomware operators shutting down VMs before encrypting VHDX files (T1529, T1486). Correlate with Hyper-V-VMMS logs and Security 4688 for vmwp.exe.

# purpose

Records Hyper-V worker process events for virtual machines on the host. Learn documents that the worker process logs an event warning the administrator when a VM is configured with more virtual processors than physical cores (event ID 3498, recommending SMT be enabled for the VM), and that worker events such as partition creation failures (0x800705AA) help diagnose failed live or quick migrations.
