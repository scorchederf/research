---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Edge\User Data\Default\History'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - edge
  - browser
  - forensics
aliases:
  - "History"
  - "Edge browsing history"
url:
  - https://learn.microsoft.com/deployedge/edge-learnmore-create-user-directory-vars
  - https://learn.microsoft.com/legal/microsoft-edge/privacy
  - https://learn.microsoft.com/deployedge/microsoft-edge-policies/userdatadir
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Edge\User Data\Default\History

# description

`History` is a file in the Microsoft Edge Default profile folder (`C:\Users\<Current-user>\AppData\Local\Microsoft\Edge\User Data\Default`, shown as **Profile path** on `edge://version`). The profile location can be changed with the `UserDataDir` policy or `--user-data-dir` flag.

## simple description

> ### 2026-11-29 Claude said
> This is the Microsoft Edge browsing history database for the default profile. It is a SQLite database (Chromium format) with tables such as `urls`, `visits` and `downloads`, recording visited URLs, titles, visit counts, timestamps and downloaded files. It is locked while Edge is running, so copy it before parsing.
>
> **SOC NOTE**: Core web-activity artifact: shows phishing link clicks, malware download sources and URLs (MITRE ATT&CK T1566.002, T1189, T1105), plus downloads with their source URL and save path. Parse with tools like Hindsight or DB Browser for SQLite; timestamps are WebKit microseconds since 1601-01-01 UTC.
>

# purpose

Learn: all Edge history data is stored locally on the device and organized per Edge profile; history images are kept for the duration the history exists (90 days) and can be turned off via **Save screenshots of site for History**. Learn does not document the `History` file itself.

