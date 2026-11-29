---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Network\Cookies'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - browser
  - credential-access
aliases:
  - Cookies
  - Chrome Cookies
url:
  - https://learn.microsoft.com/answers/a/12990340
---

**fullpath**:C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Network\Cookies

# description

The Chrome browser cookie database for the Default profile. Microsoft Learn mentions it only in a Microsoft Q&A answer that lists `Default\Network\Cookies` (together with `Local State` and `Login Data`) among the Chromium browser files whose secrets are protected with DPAPI and that can be restored from a shadow copy.

## simple description

> ### 2026-11-29 Claude said
> This file is the SQLite database where Google Chrome stores website cookies for the default browser profile. Cookies keep you signed in to websites and hold session state. The cookie values are encrypted with a key kept in the profile's `Local State` file, and that key is itself protected by Windows DPAPI (or, in newer Chrome versions, app-bound encryption). It is not a Windows component; it ships with Google Chrome.
>
> **SOC NOTE**: Stealing session cookies lets an attacker replay authenticated web sessions and bypass MFA (MITRE ATT&CK T1539 Steal Web Session Cookie, T1555.003 Credentials from Web Browsers). Infostealers commonly copy this file plus `Local State`; unexpected processes (not chrome.exe) opening it, or copies in temp folders, are strong indicators. Forensically it reveals visited sites and session timelines.
>

# purpose

Per the Microsoft Q&A answer, Windows protects browser cookies and passwords with DPAPI, whose master key is unlocked by the user's sign-in credential; if the DPAPI master key cannot be unlocked, the browser cannot read this data and users lose their signed-in sessions. The answer lists `Default\Network\Cookies` (and the same files for Chrome or other Chromium browsers) as files to copy back from a shadow copy, deleting matching `-journal` / `-wal` files next to the database.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
