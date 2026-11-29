---
created: 2026-11-29
fullpath: 'C:\Windows\Downloaded Program Files'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - internet-explorer
  - activex
  - legacy
aliases:
  - Downloaded Program Files
url: []
---

**fullpath**:C:\Windows\Downloaded Program Files

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder is where Internet Explorer stored ActiveX controls and Java applets that web pages downloaded and installed, along with their .inf setup files. In Explorer it shows a special view listing installed controls with status and version. It is a legacy feature; modern browsers do not use ActiveX, so on current systems the folder is usually empty.
>
> **SOC NOTE**: Historically used by drive-by downloads and malicious ActiveX controls to gain code execution and persistence (MITRE T1189 Drive-by Compromise, T1218 abusing registered COM objects). Any recent .ocx, .dll or .inf files here on a modern system are suspicious; check signatures, timestamps and the related CLSID registrations under HKLM\SOFTWARE\Classes\CLSID and the Code Store Database\Distribution Units key.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
