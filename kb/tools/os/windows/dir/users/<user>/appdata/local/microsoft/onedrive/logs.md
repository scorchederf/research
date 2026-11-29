---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\OneDrive\logs'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - onedrive
  - logs
aliases:
  - logs
url:
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\OneDrive\logs

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder holds the diagnostic logs of the OneDrive sync app, which is installed per user under `%LOCALAPPDATA%\Microsoft\OneDrive`. Subfolders such as `Personal`, `Business1` and `Common` contain obfuscated binary `.odl`/`.odlgz` logs plus `.aodl` files and keystores. Microsoft support uses them to troubleshoot sync problems. They are not plain text and need a parser to read.
>
> **SOC NOTE**: OneDrive ODL logs can show file sync, upload, rename and delete activity, useful for data exfiltration investigations (MITRE ATT&CK T1567.002 Exfiltration to Cloud Storage); open-source parsers (e.g. ODL parser) decode them. OneDrive.exe is also a known DLL sideloading target from this user-writable location (T1574.002).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
