---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-WinINet-Config%4ProxyConfigChanged.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - evtx
  - proxy
aliases:
  - Microsoft-Windows-WinINet-Config/ProxyConfigChanged
url:
  - https://learn.microsoft.com/windows/win32/wininet/about-wininet
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-WinINet-Config%4ProxyConfigChanged.evtx

# description

This is the event log file for the `Microsoft-Windows-WinINet-Config/ProxyConfigChanged` channel. WinINet is the Windows Internet API used by desktop client applications that share the user's Internet Options proxy settings, cookies and credential cache. Microsoft Learn does not document this specific channel or its events.

## simple description

> ### 2026-11-29 Claude said
> This file stores events written when the WinINet (Internet Options) proxy configuration changes for a user. WinINet proxy settings are the ones shown under Internet Options > LAN settings and used by many desktop apps and legacy browsers. The log typically records that the proxy settings were changed and by which process. It is a small, often overlooked log.
>
> **SOC NOTE**: Malware and adversary-in-the-middle tooling change proxy settings to route traffic through attacker infrastructure or a local proxy (T1090 Proxy, T1557). Events here help time when the proxy was altered; correlate with changes under `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` (ProxyEnable, ProxyServer, AutoConfigURL) and with the process that made them.
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
