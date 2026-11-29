---
created: 2026-11-29
fullpath: 'HKCU\Software\Microsoft\Office\16.0\Word\Security\Trusted Documents\TrustRecords'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - office
  - forensics
aliases:
  - "TrustRecords"
  - "Trusted Documents"
url:
  - https://learn.microsoft.com/microsoft-365-apps/security/internet-macros-blocked
  - https://learn.microsoft.com/windows/win32/shell/about-user-profiles
---

**fullpath**:HKCU\Software\Microsoft\Office\16.0\Word\Security\Trusted Documents\TrustRecords

# description

Per-user registry key used by Microsoft Word (Office 16.0, i.e. Office 2016 and later / Microsoft 365 Apps) for the Trusted Documents feature. Microsoft Learn explains that when a user selects **Enable Content** on the Trust Bar for a file containing VBA macros, the file is added as a Trusted Document and macros are allowed to run. Related features are Trusted Locations, Trusted Publishers and the VBA Macro Notification Settings policy.

## simple description

> ### 2026-11-29 Claude said
> This key lists Word documents that the user has chosen to trust, usually by clicking "Enable Content" or "Enable Editing" on the yellow security bar. Each value name is the path of a document, and the binary data contains a timestamp and a flag showing what was trusted. Once a document is trusted, Word opens it later without asking again, including running its macros. Similar keys exist for Excel and PowerPoint.
>
> **SOC NOTE**: Key evidence for macro-based initial access (T1566.001 Spearphishing Attachment, T1204.002 Malicious File, T1059.005 Visual Basic). A value pointing to a document in Downloads, Temp or an Outlook attachment cache folder (Content.Outlook / INetCache) shows the user enabled content on that file; the last 4 bytes of the data are commonly FFFFFF7F when macros were enabled. The embedded FILETIME helps place the click on the timeline. Parse from the user's NTUSER.DAT in offline analysis.
>

# purpose

Records documents that the user has trusted so that, per Learn, a file the user previously opened and enabled content for is considered trusted and its macros are enabled on later opens (step 6 of Office's macro evaluation flow for files from the internet). Trusted Locations, Trusted Publisher signatures and macro policies are evaluated before this check.

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |
| backing file | `NTuser.dat` (loaded at logon and mapped to HKEY_CURRENT_USER) |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Microsoft\Office\16.0\Word\Security\Trusted Documents\TrustRecords"` | List the key's values. |
