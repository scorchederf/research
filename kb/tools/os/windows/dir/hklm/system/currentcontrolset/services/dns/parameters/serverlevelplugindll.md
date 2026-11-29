---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters\ServerLevelPluginDll'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - dns
  - persistence
aliases:
  - ServerLevelPluginDll
  - serverlevelplugindll
url:
  - https://learn.microsoft.com/windows-server/administration/windows-commands/dnscmd
  - https://learn.microsoft.com/windows-server/networking/dns/network-ports
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters\ServerLevelPluginDll

# description

The DNS Server service setting that holds the path of a custom server-level plug-in DLL, under the DNS Server `Parameters` key. It is configured with `dnscmd /config /serverlevelplugindll` on Windows Server running the DNS Server role.

## simple description

> ### 2026-11-29 Claude said
> ServerLevelPluginDll tells the Windows DNS Server service to load a custom DLL that can answer name queries. It lives under the DNS service's Parameters key and is normally empty or absent. When set, the DNS service (dns.exe, running as SYSTEM, often on a domain controller) loads the DLL at service start. It is a legitimate but rarely used extension point.
>
> **SOC NOTE**: Well-known abuse: members of DnsAdmins can set this value and restart DNS to run arbitrary code as SYSTEM on a domain controller (MITRE ATT&CK T1574 Hijack Execution Flow, privilege escalation; also persistence). Any non-empty value is highly suspicious; check DNS Server event logs, `dnscmd` command lines, and the DLL path (often a UNC share).
>

# purpose

Per the `dnscmd /config` reference, `/serverlevelplugindll [<dllpath>]` specifies the path of a custom plug-in. When the path is a valid DNS server plug-in, the DNS server calls functions in it to resolve name queries outside the scope of all locally hosted zones; out-of-scope names fall back to forwarding or recursion. If no path is specified, the DNS server stops using a previously configured plug-in. Other settings in `HKLM\System\CurrentControlSet\Services\DNS\Parameters` (such as `EnableEDNSProbes`) are documented separately.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters\ServerLevelPluginDll"` | List the key's values. |
| `dnscmd /config /serverlevelplugindll <dllpath>` | Set the path of the custom DNS server plug-in. |
| `dnscmd /config /serverlevelplugindll` | Stop using a previously configured plug-in. |
