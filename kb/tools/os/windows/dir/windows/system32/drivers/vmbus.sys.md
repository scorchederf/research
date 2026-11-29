---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\vmbus.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - driver
  - hyper-v
aliases:
  - vmbus.sys
  - VMBus
  - Virtual Machine Bus
url:
  - https://learn.microsoft.com/windows-server/virtualization/hyper-v/architecture
  - https://learn.microsoft.com/windows-hardware/drivers/network/overview-of-hyper-v
  - https://learn.microsoft.com/troubleshoot/windows-server/virtualization/vmbus-device-not-load
  - https://learn.microsoft.com/security-updates/securitybulletins/2010/ms10-102
---

**fullpath**:C:\Windows\System32\drivers\vmbus.sys

# description

`vmbus.sys` is the kernel driver for the Hyper-V Virtual Machine Bus (VMBus), a channel-based communication mechanism used for inter-partition communication and device enumeration. VMBus is installed with Hyper-V Integration Services. Related components: Virtualization Service Providers (VSPs) in the parent partition and Virtualization Service Clients (VSCs) in child partitions.

## simple description

> ### 2026-11-29 Claude said
> vmbus.sys is the Hyper-V driver that lets a virtual machine talk to its host. Virtual disks, network cards and other synthetic devices send their traffic over this bus instead of emulating real hardware. It is present on Hyper-V hosts and on Windows guests running on Hyper-V or Azure, and on modern Windows it is also used by virtualization-based security features. It is a normal, Microsoft-signed system driver.
>
> **SOC NOTE**: Its presence and loaded state (Device Manager, `driverquery`) reveal that a host is a Hyper-V/Azure guest, which malware checks for sandbox evasion (MITRE ATT&CK T1497.001). VMBus is a guest-to-host attack surface: bugs in it or VSPs enable VM escape or host DoS (e.g. CVE-2010-3960 / MS10-102). An unsigned or relocated vmbus.sys is a red flag.
>

# purpose

Provides the logical inter-partition channel of Hyper-V. Child partitions have no direct hardware access; requests to virtual devices are redirected over VMBus (or the hypervisor) to VSPs in the management OS. Enlightened I/O for storage, networking, graphics and input uses VMBus directly, bypassing device emulation. If the VMBus device fails to load in a guest (Code 10/12), the guest typically needs an APIC HAL.


