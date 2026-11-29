---
created: 2026-11-29
fullpath: 'C:\ProgramData\ScreenConnect Client'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - rmm
  - directory
aliases:
  - ScreenConnect Client
url:
---

**fullpath**:C:\ProgramData\ScreenConnect Client

# description

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder belongs to ScreenConnect (ConnectWise Control), a commercial remote support / remote access tool. The client agent installed on a managed computer can keep data such as configuration, cached files or session-related content in ProgramData. ScreenConnect agents normally run as a Windows service named like `ScreenConnect Client (<id>)` with binaries under Program Files. Legitimate IT teams use it, but so do attackers and tech-support scammers.
>
> **SOC NOTE**: Unexpected ScreenConnect installs are a common sign of hands-on-keyboard intrusion or scam activity (T1219 Remote Access Software); it was also abused after CVE-2024-1709/1708 server exploitation. Check service creation (System 7045), the relay host in the service ImagePath / config, files transferred into this and related folders, and ScreenConnect entries in the Application log. Confirm with IT whether the instance is sanctioned.
> _Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
