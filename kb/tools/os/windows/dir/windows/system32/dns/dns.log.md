---
created: 2026-11-29
fullpath: 'C:\Windows\System32\dns\dns.log'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - log
  - dns
  - windows-server
aliases:
  - dns.log
  - DNS debug log
url:
  - https://learn.microsoft.com/windows-server/networking/dns/dns-logging-and-diagnostics
  - https://learn.microsoft.com/windows/win32/dns/microsoftdns-server
  - https://learn.microsoft.com/powershell/module/dnsserver/set-dnsserverdiagnostics?view=windowsserver2025-ps
---

**fullpath**:C:\Windows\System32\dns\dns.log

# description

`Dns.log` is the DNS Server debug log of the Windows Server DNS Server role, located by default in `%windir%\system32\dns`. It provides detailed data about DNS information sent and received by the server, similar to a packet capture. It is configured from DNS Manager (Debug Logging tab), the `Set-DnsServerDiagnostics` cmdlet or the WMI `MicrosoftDNS_Server.LogFilePath` property, and is separate from the DNS audit and analytic event logs.

## simple description

> ### 2026-11-29 Claude said
> `dns.log` is a plain-text debug log that a Windows DNS server writes when an admin turns on debug logging. Each line records a DNS packet: time, direction (sent/received), client IP, protocol, query type and the name asked for. It is off by default because it is heavy on disk and CPU. On domain controllers it is one of the few places to see which hosts looked up which domains.
>
> **SOC NOTE**: Use it to find clients resolving malicious or C2 domains, DNS tunnelling (long/high-entropy subdomains, many TXT queries; T1071.004) and DGA activity. The DNS log path was historically abused with DnsAdmins/ServerLevelPluginDll and log path tricks; since the 2026-11 updates only paths under `C:\Windows\System32\dns\` are honored and Event ID 506 is logged when a path is relocated. Watch for debug logging being disabled or the file being cleared (T1070).
>

# purpose

`Dns.log` contains DNS Server debug logging activity. By default all debug logging options are disabled; when selectively enabled the DNS Server service performs trace-level logging of selected events or messages for troubleshooting. Debug logging can be resource intensive and should only be used temporarily.

Options include packet direction (Send/Receive), content (standard queries, updates, notifies), transport (UDP/TCP), packet type (request/response), IP address filtering, file name and maximum size. `MicrosoftDNS_Server.LogFilePath` defaults to `%system32%\dns\dns.log`; relative paths are relative to `%Systemroot%\System32` and UNC paths are not supported.

Starting with the 2026-11 cumulative updates (KB5131080, KB5131090, KB5131085, KB5131291), DNS Server only honors debug log paths under `C:\Windows\System32\dns\`. A configured path outside it causes Event ID 506 and relocation to `C:\Windows\System32\dns\log\dns.log`. Changing `LogFilePath` requires local Administrators membership; DnsAdmins members who aren't local administrators get Access denied.

`Set-DnsServerDiagnostics -All $true` implicitly enables `-EnableLogFileRollover`, so new log files are started when the maximum size is reached.
