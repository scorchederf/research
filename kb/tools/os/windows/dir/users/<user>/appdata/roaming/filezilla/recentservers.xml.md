---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\FileZilla\recentservers.xml'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - credentials
  - ftp
aliases:
  - recentservers.xml
url: []
---

**fullpath**:C:\Users\<user>\AppData\Roaming\FileZilla\recentservers.xml

# description

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

## simple description

> ### 2026-11-29 Claude said
> This XML file is created by the FileZilla FTP/SFTP client and lists servers the user recently connected to. Each entry stores the host, port, protocol and username, and often the password encoded in Base64 (not encrypted) unless a master password is set. A companion file, `sitemanager.xml`, holds saved sites. It lives in the user's roaming profile.
>
> **SOC NOTE**: Credential stores like this are harvested by infostealers and post-exploitation tools (T1552.001 Credentials In Files, T1555). For investigations, it reveals FTP servers the user or an attacker contacted, useful for spotting data exfiltration over FTP (T1048). Check file modification time against the incident window.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_


