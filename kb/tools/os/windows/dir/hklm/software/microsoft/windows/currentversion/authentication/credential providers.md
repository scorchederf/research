---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - authentication
  - persistence
aliases:
  - Credential Providers
url:
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-credentialproviders
  - https://learn.microsoft.com/windows/win32/secauthn/credential-providers-in-windows
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers

# description

The registry key that lists the registered credential providers and their GUIDs (CLSIDs). Credential providers are the Windows components (password, PIN, smart card, Windows Hello and third-party providers) that collect and serialize user credentials at logon; related policies are in CredentialProviders.admx.

## simple description

> ### 2026-11-29 Claude said
> This key lists every credential provider registered on the machine, each as a subkey named by its CLSID. Credential providers are the plug-ins LogonUI loads to show sign-in options like password, PIN, smart card or fingerprint. Third-party vendors (MFA, password reset tools) add their own providers here. LogonUI loads the provider DLLs referenced through these CLSIDs into a SYSTEM process at the logon screen.
>
> **SOC NOTE**: A malicious credential provider runs as SYSTEM in LogonUI and sees plaintext credentials typed at logon, giving both persistence and credential theft (MITRE ATT&CK T1556 Modify Authentication Process, T1547 Boot or Logon Autostart Execution). Baseline the CLSID subkeys and alert on new ones; resolve each CLSID under `HKCR\CLSID\{GUID}\InprocServer32` to check the DLL is signed and expected.
>

# purpose

Microsoft Learn states that a list of registered credential providers and their GUIDs can be found at this key. The GUIDs are used by the `DefaultCredentialProvider` policy (assign a default credential provider on the other user tile) and the `ExcludedCredentialProviders` policy (CLSIDs of providers to exclude from authentication). Windows includes system credential providers such as password, PIN, smart card and Windows Hello, and OEMs and enterprises can add third-party providers (V1 and V2 are supported).

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

| subkey | description |
| --- | --- |
| `{CLSID}` | One subkey per registered credential provider, named by its GUID. |

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\Credential Providers"` | List the key's values. |
