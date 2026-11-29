---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\HTTPERR\httperr1.log'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - log
  - http
aliases:
  - httperr1.log
  - HTTPERR log
  - HTTP Server API error log
url:
  - https://learn.microsoft.com/windows/win32/http/configuring-http-server-api-error-logging
  - https://learn.microsoft.com/windows/win32/http/error-logging-in-the-http-server-api
  - https://learn.microsoft.com/windows/win32/http/types-of-errors-logged-by-the-http-server-api
  - https://learn.microsoft.com/windows/win32/http/error-logging-in-windows-server-2003-sp1
  - https://learn.microsoft.com/troubleshoot/developer/webapps/iis/site-behavior-performance/troubleshoot-http-error-code
---

**fullpath**:C:\Windows\System32\LogFiles\HTTPERR\httperr1.log

# description

httperr1.log is the first error log file written by the HTTP Server API kernel driver (HTTP.sys). HTTP.sys logs errors it handles itself (such as parse errors, connection time-outs and orphaned requests) so that they do not flood an event log or application handler; these requests may never reach IIS and therefore do not appear in IIS logs. Related logs are the IIS W3C logs (usually C:\inetpub\logs\Logfiles) and Failed Request Tracing (FREB).

## simple description

> ### 2026-11-29 Claude said
> httperr1.log is a text log written by HTTP.sys, the Windows kernel component that receives HTTP traffic before IIS or any other HTTP.sys-based app sees it. When HTTP.sys rejects or drops a request (bad request, timeout, service unavailable, app pool crash), it writes a line here instead of passing it on. Files roll over by size as httperr1.log, httperr2.log and so on. Each line records date, time, client and server IP/port, method, URI, status and a reason phrase.
>
> **SOC NOTE**: Useful for spotting web scanning, malformed-request exploit attempts (e.g. HTTP.sys range header bugs such as CVE-2015-1635, CVE-2022-21907) and DoS against IIS, WinRM, WSUS or other HTTP.sys listeners (T1190, T1595, T1499), because these requests often never reach IIS logs. Check client IPs, odd URIs and BadRequest/Header/URL reason phrases. Attackers with admin rights may delete these files (T1070.004); gaps in the httperrN sequence are worth noting.
>

# purpose

- Records errors handled directly by the HTTP Server API: error responses sent to clients (for example 400 parse errors, after which the connection is terminated), connection time-outs, and orphaned requests left when a user-mode process terminates unexpectedly.
- Files are named `httperr` + sequence number + `.log` (for example httperr4.log) and cycle when they reach `ErrorLogFileTruncateSize` (minimum and default 1 MB).
- The format follows W3C log conventions (from Windows Server 2003 SP1 with W3C style headers); the last field of each line is a Reason Phrase.
- Default folder is `%SystemRoot%\System32\LogFiles` with an `HTTPERR` subfolder; only Administrators and Local System have access.
- Configured under `HKLM\System\CurrentControlSet\Services\HTTP\Parameters`:

| registry value | description |
| --- | --- |
| `EnableErrorLogging` | DWORD; 1 enables (default), 0 disables error logging. |
| `ErrorLogFileTruncateSize` | DWORD; maximum log file size in bytes, default and minimum 1 MB (0x100000). |
| `ErrorLoggingDir` | String; folder under which HTTP.sys creates the HTTPERR subfolder. Default `%SystemRoot%\System32\LogFiles`. |
| `ErrorLoggingFields` | DWORD bitmask of fields to log; default 0x7c884c7, all fields 0x7dff4e7. Requires an HTTP service restart. |

- Settings are read when the driver starts; restart with `net stop http` and `net start http`.

Selected Reason Phrases (from Learn):

| reason phrase | description |
| --- | --- |
| `AppOffline` | 503; application taken offline because of application errors. |
| `AppPoolTimer` | 503; application pool process too busy. |
| `BadRequest` | Parse error while processing a request. |
| `Connection_Abandoned_By_AppPool` | Worker process crashed or orphaned a pending request. |
| `Connection_Dropped` | Client disconnected or reset before the response was logged. |
| `ConnLimit` | 503; site connection limit reached. |
| `Forbidden` | Forbidden element or sequence encountered while parsing. |
| `Header` | Parse error in a header. |
| `QueueFull` | 503; application request queue full. |
| `Timer_ConnectionIdle` | Connection expired while idle (default 2 minutes). |
| `Timer_MinBytesPerSecond` | Client receiving response slower than 150 bytes/sec. |
| `URL` | Parse error while processing a URL. |
| `URL_Length` | URL exceeded the maximum allowed size. |
| `Verb` | Parse error while processing a verb. |
| `Version_N/S` | 505; HTTP version not supported. |
