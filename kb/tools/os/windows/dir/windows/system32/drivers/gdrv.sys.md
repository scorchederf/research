---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\gdrv.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - driver
  - vulnerable-driver
  - byovd
aliases:
  - gdrv.sys
url:
  - https://learn.microsoft.com/answers/a/7923402
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules
  - https://learn.microsoft.com/windows/security/operating-system-security/driver-security/malicious-and-vulnerable-driver-blocklists
  - https://learn.microsoft.com/defender-endpoint/tamper-resiliency
---

**fullpath**:C:\Windows\System32\drivers\gdrv.sys

# description

`gdrv.sys` is a third-party kernel driver. A Microsoft Q&A thread on Learn shows an antivirus anti-tampering feature reporting it as "a vulnerable driver" and blocking it. Microsoft documents the vulnerable driver blocklist, the ASR rule **Block abuse of exploited vulnerable signed drivers** and App Control for Business as the controls against such drivers.

## simple description

> ### 2026-11-29 Claude said
> gdrv.sys is the GIGABYTE low-level hardware access driver installed by GIGABYTE motherboard/graphics utilities (App Center, EasyTune, AORUS tools). It lets user-mode software read and write physical memory, MSRs and I/O ports. Older signed versions contain a well-known flaw (CVE-2018-19320) that lets any local process read/write arbitrary kernel memory. On a normal PC it is legitimate only if GIGABYTE tools are installed.
>
> **SOC NOTE**: Classic "bring your own vulnerable driver" (BYOVD, T1068 / T1014 / T1562.001) target: RobbinHood ransomware dropped gdrv.sys to disable driver signature enforcement and kill security products. Investigate new service creation (System 7045, Sysmon 6 driver load) for gdrv.sys outside a GIGABYTE install, check hashes against the Microsoft vulnerable driver blocklist, and review CodeIntegrity/Operational events (3076/3077) for blocked loads.
>

# purpose

Microsoft's vulnerable driver blocklist hardens systems against non-Microsoft drivers with known vulnerabilities an attacker could exploit to elevate privileges in the Windows kernel, malicious behaviors, or behaviors that circumvent the Windows security model. Since the Windows 11 2022 update the blocklist is enabled by default, is updated quarterly and delivered through monthly Windows updates, and is also enforced when HVCI, Smart App Control or S mode is active. The ASR rule prevents a vulnerable signed driver from being written to disk but doesn't stop an existing driver from loading; the blocklist or an App Control policy does, after a reboot. Microsoft Learn does not document gdrv.sys's own function.
