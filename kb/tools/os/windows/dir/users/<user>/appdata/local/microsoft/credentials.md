---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Credentials'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - credentials
  - dpapi
aliases:
  - Credentials
  - Credential Manager store
  - Windows Vault
url:
  - https://learn.microsoft.com/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication
  - https://learn.microsoft.com/answers/a/12990340
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Credentials

# description

Per-user folder holding Credential Manager credential files. Credential Manager (Control Panel, Windows 7 / Server 2008 R2 and later) saves credentials from browsers and Windows applications in special encrypted folders under the user's profile, and these files are protected with DPAPI. A roaming counterpart exists at `AppData\Roaming\Microsoft\Credentials`.

## simple description

> ### 2026-11-29 Claude said
> This hidden folder stores saved passwords from Windows Credential Manager, such as saved RDP logins, mapped drive credentials and some app logins. Each file is an encrypted blob protected by the user's DPAPI master key. Normally only that user, once logged on, can decrypt them. You can list the entries with `cmdkey /list`.
>
> **SOC NOTE**: A prime target for credential theft (MITRE ATT&CK T1555.004 Windows Credential Manager, T1555): tools such as Mimikatz `dpapi::cred` decrypt these blobs with master keys from `%APPDATA%\Microsoft\Protect`. Watch for unusual processes reading this folder, file copies of it, and `vaultcmd`/`cmdkey` usage; Microsoft-Windows-Crypto-DPAPI/Operational logs master key activity.
>

# purpose

Stores Credential Manager credentials so applications that use the Credential Manager APIs can automatically supply saved credentials to other computers and websites; if a new credential is accepted, the previous one is overwritten. Because the files depend on the user's DPAPI master key, they become unreadable when the master key cannot be decrypted; Microsoft Q&A guidance for recovery copies `AppData\Local\Microsoft\Credentials` from a shadow copy, copying only files that don't already exist.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
