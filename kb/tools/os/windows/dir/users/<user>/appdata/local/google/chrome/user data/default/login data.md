---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Login Data'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - browser
  - credentials
aliases:
  - Login Data
url: []
---

**fullpath**:C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Login Data

# description

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is a SQLite database file used by Google Chrome to store saved website logins for the Default browser profile. Each row holds the site URL, the username and the password, which is encrypted with a key protected by Windows DPAPI for the logged-on user. It is created when a user lets Chrome save a password. Other profiles use their own folder (e.g. `Profile 1`) with the same file name.
>
> **SOC NOTE**: A prime target for credential theft (MITRE ATT&CK T1555.003 Credentials from Web Browsers). Infostealers (RedLine, Raccoon, Lumma) and tools like LaZagne or SharpChrome copy this file and the `Local State` key file to decrypt passwords. Look for non-Chrome processes reading or copying `Login Data` and for staging copies in temp folders; the database itself shows saved sites and usernames, plus timestamps of creation and last use.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
