---
created: 2026-11-29
fullpath: 'C:\Program Files\Microsoft\Exchange Server\V15\Logging\HttpProxy'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - exchange
  - logs
aliases:
  - HttpProxy
  - HttpProxy protocol logs
url:
  - https://learn.microsoft.com/exchange/management/health/troubleshooting-owa-proxy-health-set
  - https://learn.microsoft.com/exchange/management/health/troubleshooting-ecp-proxy-health-set
  - https://learn.microsoft.com/exchange/management/health/troubleshooting-autodiscover-proxy-health-set
  - https://learn.microsoft.com/exchange/management/health/troubleshooting-ews-proxy-health-set
---

**fullpath**:C:\Program Files\Microsoft\Exchange Server\V15\Logging\HttpProxy

# description

`%ExchangeInstallPath%Logging\HttpProxy` holds the HTTP proxy protocol logs written by Client Access services on Exchange Server 2013 and later. Logs are kept in one subfolder per protocol. Microsoft's health set troubleshooting (OWA.Proxy, ECP.Proxy, Autodiscover.Proxy, EWS.Proxy, OAB.Proxy, Outlook.Proxy) points to these logs first.

## simple description

> ### 2026-11-29 Claude said
> These are CSV logs of every HTTP request that the Exchange front end proxies to a mailbox server, split into folders per protocol (Owa, Ecp, Autodiscover, Ews, Mapi, Rpc and so on). Each line records who made the request, the URL, the backend server and the result. Admins use them to troubleshoot client connectivity.
>
> **SOC NOTE**: Key evidence for Exchange exploitation: ProxyLogon (CVE-2021-26855) hunting looks for `AuthenticatedUser` empty and `AnchorMailbox` containing `ServerInfo~*/*` in these logs, and ProxyShell/ProxyNotShell show suspicious `autodiscover.json` requests with `/mapi/` or `powershell` (MITRE ATT&CK T1190). Preserve them early, since circular logging deletes old files.
>

# purpose

Holds Client Access HTTP proxy protocol logs in `%ExchangeInstallPath%Logging\HttpProxy\<protocol>`. When a proxy health set alerts, the first troubleshooting step is to review the protocol logs here, then test sign-in to `https://<servername>/owa` and recycle the relevant IIS application pool.

# common files found

| file | description |
| --- | --- |
| `<protocol>\` | One subfolder per proxied protocol (for example OWA, ECP, Autodiscover, EWS, OAB, Outlook/RPC) containing that protocol's proxy logs. |
