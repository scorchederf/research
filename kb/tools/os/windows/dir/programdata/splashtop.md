---
created: 2026-11-29
fullpath: 'C:\ProgramData\Splashtop'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - remote-access
  - third-party
aliases:
  - Splashtop
  - Splashtop Business
url:
  - https://learn.microsoft.com/entra/identity/saas-apps/splashtop-tutorial
  - https://learn.microsoft.com/entra/identity/saas-apps/splashtop-provisioning-tutorial
---

**fullpath**:C:\ProgramData\Splashtop

# description

Splashtop is a third-party remote access product that Microsoft Learn documents only as a SaaS application integrated with Microsoft Entra ID for SP-initiated single sign-on and automatic user provisioning. Users sign in to the Splashtop web portal or the Splashtop Business app with their SSO account. The `C:\ProgramData\Splashtop` folder itself is not described on Microsoft Learn.

## simple description

> ### 2026-11-29 Claude said
> `C:\ProgramData\Splashtop` is the machine-wide data folder created by Splashtop remote access software (Splashtop Business, Streamer, or SOS). It typically holds configuration, logs and update data for the Splashtop Streamer service that lets someone remotely view and control the computer. Because it is under ProgramData, it applies to all users on the machine rather than one profile. Its presence means Splashtop was installed or run at some point.
>
> **SOC NOTE**: Splashtop is a legitimate remote monitoring and management (RMM) tool that attackers and ransomware operators abuse for persistent hands-on-keyboard access (MITRE ATT&CK T1219 Remote Access Software). Check whether the install is sanctioned, review Streamer log files in this folder for inbound session times and source details, and correlate with service creation (System event 7045), `SRService`/`SRManager` processes and outbound connections to Splashtop relay infrastructure.
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
