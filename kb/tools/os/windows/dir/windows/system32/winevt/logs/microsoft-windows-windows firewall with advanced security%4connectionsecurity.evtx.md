---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Windows Firewall With Advanced Security%4ConnectionSecurity.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - firewall
  - ipsec
aliases:
  - Microsoft-Windows-Windows Firewall With Advanced Security%4ConnectionSecurity.evtx
url:
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Windows Firewall With Advanced Security%4ConnectionSecurity.evtx

# description

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the ConnectionSecurity channel of the Windows Defender Firewall with Advanced Security event provider. It logs changes to IPsec connection security rules, such as rules being added, modified or deleted, and related IPsec policy processing. It sits beside the Firewall channel, which logs ordinary firewall rule changes. On most workstations without IPsec it contains few events.
>
> **SOC NOTE**: Changes to connection security rules can be used to weaken network protections or allow authenticated bypass of firewall block rules (T1562.004 Disable or Modify System Firewall). Review rule add/delete events around an intrusion and correlate with the Firewall channel (rule change events 2004/2005/2006-style) and Security log 4946-4950 policy-change audits.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:41 UTC_
