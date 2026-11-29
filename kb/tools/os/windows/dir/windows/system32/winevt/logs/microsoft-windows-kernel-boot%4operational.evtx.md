---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Kernel-Boot%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - event-log
  - boot
aliases:
  - Microsoft-Windows-Kernel-Boot%4Operational.evtx
  - Microsoft-Windows-Kernel-Boot/Operational
url: []
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Kernel-Boot%4Operational.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This file stores the Kernel-Boot Operational log, where Windows records details about each startup: the boot type (cold boot, resume from hibernation, fast startup), boot timings, and boot configuration such as Secure Boot, VSM and BitLocker-related settings. It is written very early in the boot process by the kernel. Admins use it to troubleshoot slow or failed boots.
>
> **SOC NOTE**: Gives a reliable boot/shutdown timeline to correlate with System log events 12, 13, 41 and 6008, and can show boot configuration state (for example Secure Boot or test-signing/debug settings) that attackers change to load unsigned drivers or bootkits (MITRE T1542.003 Bootkit, T1553.006 Code Signing Policy Modification). Gaps or unexpected reboots around an incident are worth checking here.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
