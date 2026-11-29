---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Protect'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - dpapi
  - credential-access
aliases:
  - Protect
  - DPAPI master keys
url:
  - https://learn.microsoft.com/answers/a/12990340
  - https://learn.microsoft.com/microsoft-desktop-optimization-pack/ue-v/uev-prepare-for-deployment
  - https://learn.microsoft.com/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata
  - https://learn.microsoft.com/troubleshoot/windows-server/certificates-and-public-key-infrastructure-pki/dpapi-masterkey-backup-failures
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Protect

# description

The per-user folder that holds the Data Protection API (DPAPI) master keys, in a subfolder named after the user's SID. It is part of Windows (DPAPI is implemented in Crypt32.dll); UE-V synchronizes it as a credential location together with `Credentials`, `Crypto` and `SystemCertificates`.

## simple description

> ### 2026-11-29 Claude said
> Windows uses DPAPI to encrypt secrets for applications, such as saved browser passwords, cookies, Credential Manager entries and Wi-Fi keys. Each user has one or more master keys stored here, under a folder named with their SID, and those keys are themselves protected by the user's password. Without these master key files, data encrypted for that user cannot be decrypted. On domain-joined machines a backup copy of each master key is also encrypted with the domain's DPAPI backup key.
>
> **SOC NOTE**: Attackers who copy this folder plus the user's password, hash or the domain DPAPI backup key can decrypt all of the user's DPAPI-protected secrets offline (MITRE ATT&CK T1555 Credentials from Password Stores, T1555.004 Windows Credential Manager, T1003). Watch for reads by non-system processes, archiving of `Protect` together with `Credentials` or browser profiles, and the Crypto-DPAPI/Operational log (event 1 master key created, 8198/8203 unprotect failures).
>

# purpose

Each time a new user is added, DPAPI generates a master key used to protect other secrets created in that user's context; the master key is stored in `%APPDATA%\Microsoft\Protect\<SID>` and is unlocked by the user's sign-in credential. `CryptProtectData` uses the user's logon credentials so that typically only the same user on the same computer can decrypt; users with roaming profiles can decrypt from another computer. On domain members, DPAPI also stores a copy of the MasterKey encrypted with the domain controller's DPAPI public key, used to recover data if the password-protected copy cannot be used. UE-V synchronizes `%UserProfile%\AppData\Roaming\Microsoft\Protect\` as a credential location. The Q&A answer notes that more than one recent key file in this folder, with Crypto-DPAPI events 8198/8203/3, indicates a new master key was created under a different credential.

# common files found

| file | description |
| --- | --- |
| `<SID>\` | Subfolder named after the user's SID containing the DPAPI master key files (hidden/system files), one per key GUID. |
