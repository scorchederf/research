---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\Notifications\wpndatabase.db'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - forensics/notifications
aliases:
  - wpndatabase.db
url: []
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\Notifications\wpndatabase.db

# description

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

## simple description

> ### 2026-11-29 Claude said
> wpndatabase.db is a per-user SQLite database used by the Windows Push Notification platform to store toast notifications, badges and tiles shown in the Action Center/Notification Center. Each row includes the app that raised the notification, the XML payload (often containing message text, email subjects or chat snippets) and arrival/expiry timestamps. It is located in the user's local AppData with accompanying -wal and -shm files.
>
> **SOC NOTE**: Valuable for reconstructing user activity and communications (email/chat previews, Teams messages, security alerts, Defender detections) even after the source app data is deleted. Check the -wal file for recent records. May reveal phishing lures or MFA push prompts relevant to T1621 (MFA Request Generation).
>
> _Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:32 UTC_


