---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Microsoft\Protect'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - dpapi
  - credentials
aliases:
  - Protect
url:
---

**fullpath**:C:\Windows\System32\Microsoft\Protect

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> This protected folder holds the machine-level DPAPI master keys used by the SYSTEM account and by data encrypted with the local-machine flag. Inside is usually an `S-1-5-18` folder, with a `User` subfolder, containing GUID-named master key files and a `Preferred` file. Windows services use these keys to protect secrets such as Wi-Fi passwords, scheduled task credentials and some certificate private keys. The keys themselves are protected by the `DPAPI_SYSTEM` LSA secret.
>
> **SOC NOTE**: Attackers with SYSTEM/admin rights pair these master keys with the DPAPI_SYSTEM secret (from the SECURITY hive) to decrypt machine secrets (MITRE ATT&CK T1555, T1552.004; Mimikatz `dpapi::masterkey`, SharpDPAPI `machinetriage`). Watch for access to this folder or copies of SYSTEM/SECURITY hives.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
