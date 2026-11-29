---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - outlook
  - windows
aliases:
  - "Content.Outlook"
  - "Outlook secure temp folder"
url:
  - https://learn.microsoft.com/answers/a/12429372
  - https://learn.microsoft.com/troubleshoot/outlook/performance/outlook-could-not-create-the-work-file-error-when-starting
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook

# description

Content.Outlook is a subfolder of the per-user INetCache folder used by classic Outlook for Windows. The INetCache location is defined by the `Cache` value (REG_EXPAND_SZ, `%USERPROFILE%\AppData\Local\Microsoft\Windows\INetCache` on Windows 10/8.1) under `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders`; Outlook fails with "Outlook could not create the work file" if that value does not point to a valid directory.

## simple description

> ### 2026-11-29 Claude said
> This hidden folder is where classic Outlook drops a temporary copy of an email attachment when a user opens or previews it directly from a message. Outlook creates a randomly named subfolder (8 characters) and writes the attachment there before handing it to Word, Excel, a PDF reader and so on. Files are usually left behind after the message is closed, so the folder often holds a history of opened attachments.
>
> **SOC NOTE**: Prime artifact for phishing investigations (MITRE ATT&CK T1566.001 Spearphishing Attachment, T1204.002 User Execution: Malicious File): malicious documents, archives, HTML smuggling files or scripts opened from email land here, and process creation events (Sysmon 1 / 4688) with a parent of OUTLOOK.EXE and a command line pointing into Content.Outlook show which attachment was opened. The exact subfolder is stored in the `OutlookSecureTempFolder` registry value under the Outlook Security key.
>

# purpose

Per a Microsoft Q&A thread on Learn, attachments opened from Outlook emails are opened from `C:\Users\<username>\AppData\Local\Microsoft\Windows\INetCache\Content.Outlook`; with Protected View for Outlook attachments enabled, Word opens documents from this path, and clearing the folder's contents is a troubleshooting step for attachments that fail to open.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_
