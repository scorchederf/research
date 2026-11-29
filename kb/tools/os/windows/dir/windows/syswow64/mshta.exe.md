---
created: 2026-11-29
fullpath: 'C:\Windows\SysWOW64\mshta.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - lolbin
aliases:
  - mshta.exe
  - Microsoft HTML Application Host
url:
  - https://learn.microsoft.com/security-updates/securitybulletins/2006/ms06-013
  - https://learn.microsoft.com/security-updates/securitybulletins/2005/ms05-016
  - https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/design/script-enforcement
  - https://learn.microsoft.com/defender-endpoint/migrating-asr-rules
  - https://learn.microsoft.com/defender-endpoint/whats-new-in-microsoft-defender-endpoint
  - https://learn.microsoft.com/azure/defender-for-cloud/alerts-windows-machines
  - https://learn.microsoft.com/windows/iot/iot-enterprise/whats-new/windows-11-iot-enterprise-26h2
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-internetexplorer
  - https://learn.microsoft.com/intune/configmgr/mdt/scripts
---

**fullpath**:C:\Windows\SysWOW64\mshta.exe

# description

The 32-bit Microsoft HTML Application Host, which runs HTML Applications (.hta files) and is the registered handler for them. It ships with Windows (the SysWOW64 copy is used by 32-bit processes on 64-bit Windows). Running HTAs can be blocked with the Internet Explorer `DisableHTMLApplication` policy, and App Control for Business blocks all mshta code execution when a UMCI policy is active.

## simple description

> ### 2026-11-29 Claude said
> mshta.exe is a signed Windows program that opens HTA files: HTML pages with embedded VBScript or JScript that run with full user rights outside the browser sandbox. It can also run a script passed directly on the command line or fetch an HTA from a URL. Very few legitimate business apps still use it (deployment tools like MDT are an exception). This copy in SysWOW64 is the 32-bit version.
>
> **SOC NOTE**: A classic living-off-the-land binary (MITRE T1218.005 System Binary Proxy Execution: Mshta). Watch for mshta with http(s) URLs or `vbscript:`/`javascript:` arguments, mshta spawned by Office, browsers or explorer via Run dialog (ClickFix fake CAPTCHA campaigns, Lumma Stealer), mshta spawning powershell/cmd, and outbound network connections from mshta. Evidence: 4688/Sysmon 1, Sysmon 3, Prefetch MSHTA.EXE-*.pf, RunMRU.

# purpose

Hosts and executes HTML Applications. Learn notes that inline scripts passed directly to MSHTA.exe no longer execute in Windows 11 IoT Enterprise 26H2 due to security hardening, and that Defender for Endpoint and Defender for Cloud flag mshta launching PowerShell or making outbound connections as attacker behaviour.

# typical use cases

| usage | description |
| --- | --- |
| `mshta.exe Wizard.hta /definition:filename` | Run an HTA such as the MDT Deployment Wizard with arguments. |
| `%windir%\system32\mshta.exe /unregister` | Remove the .hta file association (security workaround from MS05-016/MS06-013). |
| `%windir%\system32\mshta.exe /register` | Restore the .hta file association. |
| `cacls %windir%\system32\mshta.exe /d everyone` | Deny everyone access to mshta.exe so HTAs stop working (MS06-013 workaround). |

# options

| option | description |
| --- | --- |
| `/register` | Registers mshta.exe as the handler for HTML Applications (.hta). |
| `/unregister` | Unregisters mshta.exe; users are prompted to choose a program to open .hta files. |
