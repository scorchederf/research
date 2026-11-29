---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Extensions'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - browser
  - chrome
aliases:
  - Extensions
url:
---

**fullpath**:C:\Users\<user>\AppData\Local\Google\Chrome\User Data\Default\Extensions

# description

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder holds the browser extensions installed in the default Google Chrome profile. Each extension lives in a subfolder named after its 32-letter extension ID, with a version subfolder containing `manifest.json`, scripts and images. Other profiles have their own folder (for example `Profile 1\Extensions`). It is a Google Chrome location, not a Windows one.
>
> **SOC NOTE**: Malicious or sideloaded extensions are a common persistence and data-theft mechanism (MITRE ATT&CK T1176 Browser Extensions): review `manifest.json` permissions (e.g. `<all_urls>`, `cookies`, `webRequest`), compare IDs against the Chrome Web Store, and check `Preferences`/`Secure Preferences` and the `--load-extension` command-line flag for unpacked extensions.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
