---
created: 2026-11-29
fullpath: 'C:\ProgramData\chocolatey\logs'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - chocolatey
  - log
aliases:
  - "chocolatey logs"
url:
  - https://learn.microsoft.com/azure/automation/automation-dsc-cd-chocolatey
---

**fullpath**:C:\ProgramData\chocolatey\logs

# description

Chocolatey is a package manager for Windows that installs packages from a central repository via the command line and works natively with NuGet servers. Learn does not document its `logs` folder.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the logs of Chocolatey, the command-line package manager for Windows. `chocolatey.log` records every `choco` command run, packages installed, upgraded or removed, sources used and the PowerShell install scripts executed, with timestamps. A `choco.summary.log` keeps a shorter summary.
>
> **SOC NOTE**: Useful to reconstruct software installs on a host, including tools an attacker installed through Chocolatey (MITRE ATT&CK T1072 Software Deployment Tools, T1105 Ingress Tool Transfer). Check for unusual package sources and packages such as remote access tools, and note the log runs in the SYSTEM-writable ProgramData tree.
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_
