---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\History'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - browser
  - forensics
aliases:
  - "History"
  - "Chrome History database"
url:
  []
---

**fullpath**:C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\History

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the Google Chrome browsing history database for the user's Default profile. It is an SQLite file that records visited URLs, visit times, page titles, typed URLs and download records. Chrome writes it continuously while the browser runs and keeps it locked. It is not a Microsoft component, which is why Microsoft Learn does not describe it.
>
> **SOC NOTE**: High forensic value for timeline building: tables such as `urls`, `visits` and `downloads` show phishing link clicks, malware downloads (with source URL and save path), access to webmail or cloud storage used for exfiltration, and C2 or tooling sites. Copy the file (plus `History-journal`) before parsing because it is locked while Chrome runs. Infostealers (T1555.003 Credentials from Web Browsers, T1217 Browser Information Discovery) commonly read Chrome profile files; deleted history may be recoverable from SQLite free pages.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
