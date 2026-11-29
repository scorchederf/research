---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Word\STARTUP'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - office
  - persistence
aliases:
  - STARTUP
  - Word Startup folder
url:
  - https://learn.microsoft.com/office/vba/api/word.application.startuppath
  - https://learn.microsoft.com/microsoft-365-apps/security/trusted-locations
  - https://learn.microsoft.com/answers/a/11935367
  - https://learn.microsoft.com/answers/a/12001916
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Word\STARTUP

# description

The Word Startup folder is the per-user folder from which Microsoft Word automatically loads templates and add-ins every time it starts. Its path is exposed to VBA as `Application.StartupPath`. It is a default Trusted Location for Word (subfolders not trusted).

## simple description

> ### 2026-11-29 Claude said
> Any .dotm template or .wll add-in placed here is loaded silently each time Word starts, much like Normal.dotm. It is meant for global macros and add-ins, not for templates used to create new documents. Because it is a Trusted Location, macros in files here run without the usual macro warning.
>
> **SOC NOTE**: Well-known Office persistence (T1137.001 Office Template Macros, T1137.006 Add-ins): attackers drop a macro-enabled .dotm or .wll here to run code at every Word launch, bypassing macro security. Any new file here, especially written by a non-Office process, deserves review.
>

# purpose

- Templates and add-ins located in the Startup folder are automatically loaded when Word starts; `Application.StartupPath` returns or sets this path.
- Default Word Trusted Location `Users\user_name\Appdata\Roaming\Microsoft\Word\Startup` ("User startup"); subfolders are not trusted.
- Templates here load in the background, can supply macros and keyboard shortcuts, and are not available for creating new documents (Learn Q&A).
- Unwanted add-ins can be removed by deleting them from `%appdata%\Microsoft\Word\Startup` while Word is closed (Learn Q&A).

# common files found

| file | description |
| --- | --- |
| `*.dotm` / templates | Global templates loaded at Word startup. |
| add-ins | Add-ins loaded at Word startup. |
