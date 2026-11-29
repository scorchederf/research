---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Local State'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - browser
  - chrome
  - dpapi
aliases:
  - Local State
url:
  - https://learn.microsoft.com/answers/a/12990340
---

**fullpath**:C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Local State

# description

`Local State` is a file at the root of the Google Chrome user data folder; the same file exists for Microsoft Edge and other Chromium browsers and Electron apps. A Microsoft Q&A answer notes it contains an `os_crypt` section holding the key that, together with the user's DPAPI master key, is needed to read saved logins and cookies in the profile.

## simple description

> ### 2026-11-29 Claude said
> Local State is a JSON file Chrome keeps for browser-wide settings that are not tied to a single profile, such as the list of profiles and some flags. Most importantly it stores `os_crypt.encrypted_key`, the AES key Chrome uses to encrypt saved passwords and cookies, itself wrapped with Windows DPAPI. Without this file, the `Login Data` and `Cookies` databases cannot be decrypted. It is not a Microsoft product file.
>
> **SOC NOTE**: Infostealers (RedLine, Lumma, etc.) read Local State and decrypt the key with DPAPI to steal browser passwords and session cookies (MITRE ATT&CK T1555.003 Credentials from Web Browsers, T1539 Steal Web Session Cookie). Alert on non-browser processes opening this file together with `Login Data`/`Cookies`; newer Chrome adds app-bound encryption (`app_bound_encrypted_key`).
>

# purpose

Per the Microsoft Q&A recovery guidance, `Local State` is copied with `Default\Login Data`, `Login Data For Account` and `Network\Cookies` to restore browser sign-ins; if the newest copy has no `os_crypt` section, an older copy can be used because the key does not change.
