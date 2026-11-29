---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Office\Recent'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - office
  - directory
  - forensics
aliases:
  - 'Recent'
  - 'Office Recent'
url:
  []
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Office\Recent

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> This per-user folder holds shortcut (.lnk) files and an index that Microsoft Office creates when the user opens documents in Word, Excel, PowerPoint and other Office apps. Each shortcut points to a document that was recently opened, including files on network shares or removable drives. It lives in the roaming part of the profile, so it can follow the user between computers. Newer Office versions rely more on the registry File MRU lists, so the folder may be sparse.
>
> **SOC NOTE**: Evidence of file and folder knowledge and document access (MITRE ATT&CK T1083 context, initial access via malicious documents T1566.001). LNK files keep target path, volume serial, MAC times and sometimes the machine name, which helps show a user opened a phishing attachment or data that was later exfiltrated. Pair with HKCU\Software\Microsoft\Office\16.0\<App>\User MRU, Jump Lists in %AppData%\Microsoft\Windows\Recent\AutomaticDestinations and Windows Recent LNKs.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_
