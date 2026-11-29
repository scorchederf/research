---
created: 2026-11-29
fullpath: 'C:\Windows\System32\FxsTmp'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
aliases:
  - FxsTmp
url:
---

**fullpath**:C:\Windows\System32\FxsTmp

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> FxsTmp is a temporary working folder used by the Windows Fax service (Windows Fax and Scan, FXS* components). The fax service and print driver place temporary files here while faxes are being rendered, sent or received. It is usually empty or contains short-lived files on systems where fax is installed.
>
> **SOC NOTE**: Because it lives under System32 and is writable by fax/spooler components, it has been abused as a staging or DLL drop location (e.g. malware placing payloads here to look legitimate, MITRE ATT&CK T1036.005 Match Legitimate Name or Location). Executables or DLLs in this folder are suspicious and worth investigating.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
