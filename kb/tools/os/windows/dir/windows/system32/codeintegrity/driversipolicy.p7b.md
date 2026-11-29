---
created: 2026-11-29
fullpath: 'C:\Windows\System32\CodeIntegrity\driversipolicy.p7b'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - app-control
  - code-integrity
  - driver-blocklist
aliases:
  - driversipolicy.p7b
  - Microsoft Windows Driver Policy
  - vulnerable driver blocklist
url:
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/operations/inbox-appcontrol-policies
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules
  - https://learn.microsoft.com/windows/security/operating-system-security/driver-security/malicious-and-vulnerable-driver-blocklists
---

**fullpath**:C:\Windows\System32\CodeIntegrity\driversipolicy.p7b

# description

`driversipolicy.p7b` is the policy binary of the inbox **Microsoft Windows Driver Policy** (policy ID `{d2bda982-ccf6-4344-ac5b-0b44427b6816}`), a kernel-only App Control for Business base policy that blocks known vulnerable or malicious kernel drivers. A copy also lives in the EFI system partition at `<EFI System Partition>\Microsoft\Boot\driversipolicy.p7b`. Related items: memory integrity (HVCI), the ASR rule *Block abuse of exploited vulnerable signed drivers*, and the CodeIntegrity Operational event log.

## simple description

> ### 2026-11-29 Claude said
> This file is Windows' built-in list of kernel drivers that are known to be vulnerable or malicious. Code Integrity reads it at boot and refuses to load any driver on the list. It is signed by Microsoft and updated through Windows Update, so it should not be edited by hand. It is the backbone of the Microsoft Vulnerable Driver Blocklist setting in Windows Security.
>
> **SOC NOTE**: Directly counters Bring Your Own Vulnerable Driver (BYOVD) attacks used to kill EDR (MITRE ATT&CK T1068, T1562.001, T1014). Tampering, deletion or an old timestamp on this file, or the blocklist being switched off (HKLM\SYSTEM\CurrentControlSet\Control\CI\Config VulnerableDriverBlocklistEnable = 0), is suspicious. Blocked loads appear in Microsoft-Windows-CodeIntegrity/Operational (e.g. 3023/3033/3077, policy activation 3099).
>

# purpose

Enforces the Microsoft vulnerable driver blocklist. It is active by default on Windows 11 22H2, Windows in S mode, Windows 11 SE, and anywhere memory integrity (HVCI) is on. The blocklist targets non-Microsoft drivers with known exploitable vulnerabilities, malicious behaviour or malware-signing certificates, or behaviour that circumvents the Windows security model. It is updated quarterly and delivered through monthly Windows updates; customers wanting the newest list can deploy the downloadable blocklist (renamed `SiPolicy.p7b`) and verify activation via event 3099 in *Applications and Services Logs - Microsoft - Windows - CodeIntegrity - Operational*.


