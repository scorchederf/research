---
created: 2026-11-29
fullpath: 'C:\inetpub\logs\LogFiles\W3SVC1'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/directory
  - logs/iis
aliases:
  - W3SVC1
  - IIS log files
url:
  - https://learn.microsoft.com/azure/azure-monitor/vm/data-collection-iis
  - https://learn.microsoft.com/troubleshoot/developer/webapps/iis/health-diagnostic-performance/troubleshoot-iis-perf-issues-or-app-errors
  - https://learn.microsoft.com/iis/configuration/system.applicationhost/sites/site/logfile/
  - https://learn.microsoft.com/iis/manage/provisioning-and-managing-iis/configure-logging-in-iis
  - https://learn.microsoft.com/biztalk/core/guidelines-for-resolving-iis-permissions-problems
---

**fullpath**:C:\inetpub\logs\LogFiles\W3SVC1

# description

Default IIS (Internet Information Services) 7+ log folder for the website with site ID 1 (usually Default Web Site), under the logging directory `%SystemDrive%\inetpub\logs\LogFiles`. Each site has its own `W3SVC<siteID>` folder; the location is set by the `directory` attribute of the site's `<logFile>` element or the Logging page in IIS Manager.

## simple description

> ### 2026-11-29 Claude said
> W3SVC1 holds the web access logs for the first website configured in IIS. Every HTTP request is recorded as a line with time (UTC), client IP, method, URL, query string, status code, user name and user agent. Files are rolled over on a schedule (daily by default), e.g. u_ex<date>.log.
>
> **SOC NOTE**: Primary evidence for web server compromise: webshell access (T1505.003), exploitation of public-facing apps (T1190, e.g. Exchange/ProxyShell), scanning and brute force. Look for POSTs to unusual .aspx files, odd user agents and 200 responses to suspicious paths. Attackers may delete or truncate these logs (T1070).
>

# purpose

Stores IIS log files for site ID 1. The default logging directory is `%SystemDrive%\inetpub\logs\LogFiles` (IIS 6 and earlier used `%WinDir%\System32\LogFiles`). The W3C format records fields separated by spaces with time in UTC; the `cs-username` field shows the authenticated user, with `-` for anonymous. New files are created according to the Log File Rollover schedule (hourly, daily, weekly, monthly) or a maximum file size.

# common files found

| file | description |
| --- | --- |
| `u_ex*.log` | W3C-format IIS log files; Learn's example shows a file named `u_ex12101858.log`. |

