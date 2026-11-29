---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\IdentityCRL'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
aliases:
  - IdentityCRL
url:
---

**fullpath**:C:\ProgramData\Microsoft\IdentityCRL

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> IdentityCRL is a machine-wide data folder used by the Windows Microsoft account (formerly Windows Live ID) identity client. It stores cached data that helps Windows and Microsoft apps sign users in with a Microsoft account, such as client configuration and token-related state. The name dates back to the Windows Live "Identity Client Runtime Library". Users rarely touch it directly; it is maintained by the system.
>
> **SOC NOTE**: The folder and the related HKCU/HKU `Software\Microsoft\IdentityCRL` registry keys can show which Microsoft accounts have been used on a host, useful when attributing activity to a cloud identity. Token caches here are of interest to attackers seeking cloud credential material (MITRE ATT&CK T1528 Steal Application Access Token, T1552 Unsecured Credentials); unexpected processes reading this folder deserve review.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
