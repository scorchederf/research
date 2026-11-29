---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Mozilla\Firefox\Profiles'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - browser
  - forensics
aliases:
  - "Profiles"
  - "Firefox profiles folder"
url:
  []
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Mozilla\Firefox\Profiles

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder holds the Mozilla Firefox profile folders for a user, each with a random name such as `xxxxxxxx.default-release`. A profile stores browsing history, bookmarks, cookies, saved logins, extensions and settings. It lives under Roaming AppData so it can follow the user in roaming-profile environments. Firefox is not a Microsoft product, so Microsoft Learn does not document this folder.
>
> **SOC NOTE**: Rich browser artifacts: `places.sqlite` (history, downloads, bookmarks), `cookies.sqlite`, `formhistory.sqlite`, `logins.json` with `key4.db` (saved credentials, targeted by infostealers under T1555.003), and `extensions` (malicious add-ons, T1176 Browser Extensions). Unexpected `.xpi` files or modified `prefs.js`/`user.js` (proxy, homepage) indicate tampering.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
