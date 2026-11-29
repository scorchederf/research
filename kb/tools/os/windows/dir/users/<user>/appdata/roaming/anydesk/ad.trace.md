---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\AnyDesk\ad.trace'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - anydesk
  - remote-access
  - log
aliases:
  - "ad.trace"
url: []
---

**fullpath**:C:\Users\<user>\AppData\Roaming\AnyDesk\ad.trace

# description

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

## simple description

> ### 2026-11-29 Claude said
> `ad.trace` is the per-user log file of AnyDesk, a third-party remote desktop tool. It records AnyDesk client activity such as incoming and outgoing session attempts, remote AnyDesk IDs, IP addresses, file transfers and errors. A separate `ad_svc.trace` under ProgramData covers the AnyDesk service when it is installed.
>
> **SOC NOTE**: AnyDesk is frequently abused for remote access by ransomware operators and tech-support scammers (MITRE ATT&CK T1219 Remote Access Software). Parse `ad.trace` for connection timestamps, remote IDs and source IPs; pair it with `connection_trace.txt` in the same folder and with Run key / service persistence.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

