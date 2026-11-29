---
created: 2026-11-29
fullpath: 'C:\Windows\System32\wdigest.dll'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - authentication
aliases:
  - wdigest.dll
  - Digest SSP
  - Microsoft Digest
  - WDigest
url:
  - https://learn.microsoft.com/windows-server/security/windows-authentication/security-support-provider-interface-architecture
  - https://learn.microsoft.com/windows/win32/secauthn/microsoft-digest-authentication
  - https://learn.microsoft.com/azure/governance/policy/samples/guest-configuration-baseline-windows
---

**fullpath**:C:\Windows\System32\wdigest.dll

# description

Wdigest.dll is the Digest Security Support Provider (Digest SSP, Microsoft Digest), located at %Windir%\System32\Wdigest.dll and included by default in Windows. It implements Digest authentication through SSPI and is used for Internet Explorer and IIS access and for LDAP queries. Other SSPs include Kerberos, NTLM and Schannel (Schannel.dll).

## simple description

> ### 2026-11-29 Claude said
> wdigest.dll is the Windows component that implements Digest authentication, an old challenge-response login method used mainly for HTTP and LDAP. It is loaded into LSASS as a security package. Because the Digest protocol needs the password itself, older Windows versions kept users' plaintext passwords in LSASS memory for it. Microsoft is deprecating it starting in Windows 11 22H2.
>
> **SOC NOTE**: Attackers set `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest\UseLogonCredential` = 1 (MITRE ATT&CK T1112 Modify Registry) so cleartext passwords are cached, then dump LSASS with Mimikatz `sekurlsa::wdigest` (T1003.001). Alert on any write of UseLogonCredential to 1 and on subsequent LSASS access.

# purpose

- Provides the Microsoft Digest authentication protocol. The server performs an initial authentication via a domain controller and caches a Digest session key to authenticate later requests locally.
- When WDigest authentication is enabled, Lsass.exe retains a copy of the user's plaintext password in memory, where it can be at risk of theft. If not configured, it is disabled in Windows 8.1 and Windows Server 2012 R2 and later; it is enabled by default in earlier versions. The security baseline recommends `UseLogonCredential` = 0 (Disabled) under `SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest`.
- Starting in Windows 11 22H2, Microsoft is deprecating Microsoft Digest (wDigest).
