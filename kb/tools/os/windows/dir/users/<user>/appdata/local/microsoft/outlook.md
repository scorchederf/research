---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Outlook'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - outlook
  - forensics
aliases:
  - "Outlook"
  - "%localappdata%\Microsoft\Outlook"
url:
  - https://learn.microsoft.com/microsoft-365-apps/outlook/configuration/cached-exchange-mode
  - https://learn.microsoft.com/troubleshoot/outlook/synchronization/synchronization-issues-occur-in-outlook-owa
  - https://learn.microsoft.com/troubleshoot/outlook/data-files/errors-have-been-detected-in-.ost-file
  - https://learn.microsoft.com/troubleshoot/outlook/data-files/cannot-change-the-location-of-ost-file
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Outlook

# description

Per-user local data folder of classic Microsoft Outlook for Windows (Outlook 2016 / Microsoft 365 Apps and later on Windows Vista+). It is the default location of the offline Outlook Data File (.ost) used by Cached Exchange Mode and of Offline Address Book files. The location can be changed for new profiles with the `ForceOSTPath` registry value or the "Default location for OST files" policy.

## simple description

> ### 2026-11-29 Claude said
> This folder is where classic Outlook keeps its local copy of a user's mailbox. In Cached Exchange Mode Outlook stores the whole mailbox (or a recent window of it) in an .ost file here so it works offline. The folder is hidden by default and can grow to many gigabytes. Deleting an .ost just forces Outlook to download the mailbox again.
>
> **SOC NOTE**: An .ost contains the cached mailbox, so it is a target for collection and exfiltration (T1114.001 Local Email Collection) and a source for investigating phishing emails and attachments offline. Large .pst files appearing here or copies to removable/cloud storage can indicate data theft. Outlook data-file corruption is logged as Application event ID 2000.
>

# purpose

Holds the local cache of the user's Exchange mailbox. Learn states that with Cached Exchange Mode there is always a local copy of the mailbox in an .ost file, by default in `C:\Users\<username>\AppData\Local\Microsoft\Outlook`; Outlook works from this copy and the Offline Address Book when offline and updates them in the background when online.

# common files found

| file / folder | description |
| --- | --- |
| `Outlook.ost` (or `Outlook0.ost`, `Outlook1.ost`) | Default offline data file; a number is appended if one already exists. |
| `<user@org.com>.ost` | Offline data file named after the mailbox address. |
| `Offline Address Books` | Default location for Offline Address Book files. |
