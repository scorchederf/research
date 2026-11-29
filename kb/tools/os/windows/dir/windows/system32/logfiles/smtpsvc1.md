---
created: 2026-11-29
fullpath: 'C:\Windows\System32\LogFiles\SMTPSVC1'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - smtp
  - iis
  - logs
aliases:
  - SMTPSVC1
  - SMTP log files
url:
  - https://learn.microsoft.com/biztalk/core/how-to-diagnose-problems-with-the-smtp-adapter
  - https://learn.microsoft.com/iis/web-hosting/frequently-asked-questions-faq/smtp-questions
---

**fullpath**:C:\Windows\System32\LogFiles\SMTPSVC1

# description

Default log directory for the first virtual SMTP server instance of the Windows Server SMTP service (the IIS 6.0-based SMTP Server feature). Learn documents `%WinDir%\system32\LogFiles\SMTPSVC1\` as the default location of SMTP log files on Windows Server. SMTP is configured through IIS 6.0 compatibility (Metabase), and its logging cannot be integrated with IIS logs out of the box.

## simple description

> ### 2026-11-29 Claude said
> This folder holds transaction logs from the built-in Windows Server SMTP relay service (SMTPSVC), one folder per virtual SMTP server. Each log line records a connection or SMTP command, such as the client IP, HELO/EHLO, MAIL FROM, RCPT TO and the result. Many organizations use this service as an internal mail relay for apps, scanners and scripts. Logging is disabled by default on newer versions and must be turned on in IIS 6 Manager.
>
> **SOC NOTE**: These logs show who sent mail through the server, which helps when you investigate relay abuse, internal phishing, or data exfiltration over email (T1048.003, T1114). Check for unexpected source IPs, large recipient lists or external relaying. The logs use W3C format in local text files and are easy to tamper with, so collect them early.
>

# purpose

Learn says the SMTP log files on the target SMTP server can contain information helpful for troubleshooting (for example the BizTalk SMTP adapter), and by default are located in `%WinDir%\system32\LogFiles\SMTPSVC1\`. SMTP logging is disabled by default on Windows Server 2008 SP2. The SMTP service requires the Metabase and is configured in IIS 6.0 compatibility mode.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:40 UTC_
