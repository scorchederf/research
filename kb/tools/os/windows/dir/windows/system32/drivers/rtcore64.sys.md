---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\RTCore64.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - driver
aliases:
  - RTCore64.sys
url:
---

**fullpath**:C:\Windows\System32\drivers\RTCore64.sys

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> RTCore64.sys is a third-party kernel driver that ships with MSI Afterburner (built on RivaTuner) to let the tool read and write hardware settings for overclocking and monitoring. Because it runs in the kernel, it has full access to the system. Older versions expose functions that let any local user read and write arbitrary kernel memory and I/O ports (CVE-2019-16098). It is not part of Windows.
>
> **SOC NOTE**: A classic "bring your own vulnerable driver" (BYOVD) tool: ransomware groups (e.g. BlackByte) and EDR killers drop it to disable security products and kernel callbacks (MITRE ATT&CK T1068, T1562.001, T1543.003). Look for service creation (System event 7045, Sysmon 6 driver load), the file outside an MSI Afterburner install, and enable Microsoft's vulnerable driver blocklist / HVCI and the ASR rule "Block abuse of exploited vulnerable signed drivers".
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
