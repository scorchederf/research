---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Credentials'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - credential-manager
  - credential-access
aliases:
  - Credentials
  - Credential Manager
  - Windows Vault
url:
  - https://learn.microsoft.com/windows-server/security/windows-authentication/credentials-processes-in-windows-authentication
  - https://learn.microsoft.com/windows/security/identity-protection/credential-guard/considerations-known-issues
  - https://learn.microsoft.com/microsoft-desktop-optimization-pack/ue-v/uev-prepare-for-deployment
  - https://learn.microsoft.com/answers/a/12990340
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Credentials

# description

The per-user roaming folder where Credential Manager stores saved credentials as DPAPI-encrypted files. Credential Manager is a Control Panel feature (since Windows 7 / Windows Server 2008 R2); related folders are `AppData\Local\Microsoft\Credentials` and `AppData\Roaming\Microsoft\Protect`.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the encrypted credential files behind Windows Credential Manager, such as saved RDP passwords, network share logins and generic app credentials. Each file is encrypted with the user's DPAPI master key from the Protect folder. Tools like `cmdkey /list` show the entries, but the files themselves are unreadable without the user's keys. A similar folder exists under AppData\Local.
>
> **SOC NOTE**: Attackers dump these files with the matching DPAPI master key to recover plaintext passwords (MITRE ATT&CK T1555.004 Windows Credential Manager). Look for `cmdkey`, `vaultcmd`, or tools like Mimikatz `dpapi::cred`, and for copies of this folder with `Protect`. Credential Guard protects domain credentials stored here but not generic credentials.
>

# purpose

Credential Manager stores user names and passwords for other systems and websites in the Windows Vault; credentials are saved in special encrypted folders under the user's profile, and applications that use the Credential Manager APIs can present them during logon. It stores Windows credentials, certificate-based credentials and generic credentials; domain credentials are protected by Credential Guard, generic credentials are not. UE-V synchronizes `%UserProfile%\AppData\Roaming\Microsoft\Credentials\` as a credential location. The Q&A answer lists `AppData\Local\Microsoft\Credentials` and `AppData\Roaming\Microsoft\Credentials` as the Credential Manager files to restore from a shadow copy when DPAPI master keys are lost.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
