---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Crypto-DPAPI%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - eventlog
  - dpapi
aliases:
  - Microsoft-Windows-Crypto-DPAPI%4Operational.evtx
  - Crypto-DPAPI Operational
url:
  - https://learn.microsoft.com/answers/a/12990340
  - https://learn.microsoft.com/troubleshoot/windows-server/certificates-and-public-key-infrastructure-pki/dpapi-masterkey-backup-failures
  - https://learn.microsoft.com/windows/win32/seccng/cng-dpapi
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Crypto-DPAPI%4Operational.evtx

# description

Event log file behind Event Viewer > Applications and Services Logs > Microsoft > Windows > Crypto-DPAPI > Operational. It records Data Protection API (DPAPI) master key activity such as master key creation, master key access and Unprotect failures. DPAPI (CryptProtectData / CryptUnprotectData, and DPAPI-NG on CNG) protects secrets like browser passwords, Credential Manager entries and app sessions.

## simple description

> ### 2026-11-29 Claude said
> DPAPI is the Windows service that encrypts secrets for users and the machine, using "master keys" stored under %APPDATA%\Microsoft\Protect\<SID>. This log records when master keys are created, accessed, backed up, or fail to decrypt. Admins mainly look at it when apps suddenly lose saved logins after a password reset or update.
>
> **SOC NOTE**: Relevant to credential theft (MITRE T1555 Credentials from Password Stores, T1555.003/T1555.004, and T1003 via DPAPI backup key abuse with tools like Mimikatz dpapi:: or SharpDPAPI). Bursts of master key access or Unprotect activity from unusual processes, or master key creation at odd times, can indicate secret harvesting. Pair with Security log events 4692-4695 (Audit DPAPI Activity) for richer coverage; on DCs watch for DPAPI domain backup key retrieval.
>

# purpose

Learn (Microsoft Q&A) shows this channel recording, during DPAPI master key problems:

| event ID | description |
| --- | --- |
| 1 | DPAPI created Master key. |
| 3 | Master key access failed (Success: false). |
| 8198 | DPAPI Unprotect failed, e.g. Status 0x8009000B, ReasonForFailure "Could not get the master key". |
| 8203 | Master Key decryption failed because no record of this key can be found in the Diagnostic file. |

Context from Learn: DPAPI master keys are stored in %APPDATA%\Microsoft\Protect\<SID> and unlocked by the user's sign-in credential. For domain users, a new preferred master key is backed up to a writable domain controller (RWDC); if that backup fails the master key cannot be created and error 0x80090345 is returned. The `ProtectionPolicy` value under `HKLM\Software\Microsoft\Cryptography\Protect\Providers\df9d8cd0-1501-11d1-8c7a-00c04fc297eb` set to 1 makes master keys back up locally instead.
