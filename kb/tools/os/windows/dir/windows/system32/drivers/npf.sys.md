---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\npf.sys'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - driver
aliases:
  - 'npf.sys'
  - 'NPF'
  - 'Netgroup Packet Filter'
url: []
---

**fullpath**:C:\Windows\System32\drivers\npf.sys

# description

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

## simple description

> ### 2026-11-29 Claude said
> npf.sys is the Netgroup Packet Filter kernel driver installed by WinPcap (and Npcap in WinPcap-compatible mode), not by Windows itself. It lets programs such as Wireshark, nmap and tcpdump-style tools capture and inject raw network packets. It runs as a kernel service (often named NPF or npcap). Its presence means a packet capture library was installed on the host.
>
> **SOC NOTE**: Capture drivers enable network sniffing for credentials (ATT&CK T1040 Network Sniffing) and are bundled with attacker tooling and some malware. Check service creation (7045/4697) for NPF, installation time vs. user activity, and accompanying tools (wireshark.exe, nmap.exe, dumpcap.exe).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_


