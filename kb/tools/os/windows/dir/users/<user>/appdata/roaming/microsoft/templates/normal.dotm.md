---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Templates\Normal.dotm'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - office
  - persistence
aliases:
  - Normal.dotm
  - Normal template
url:
  - https://learn.microsoft.com/answers/a/12408553
  - https://learn.microsoft.com/answers/a/12149258
  - https://learn.microsoft.com/office/vba/api/word.templates
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Templates\Normal.dotm

# description

The Microsoft Word global template, stored in the user templates folder (`%appdata%\Microsoft\Templates`). It ships with Microsoft Word / Microsoft 365 Apps and is exposed to VBA through the `NormalTemplate` property.

## simple description

> ### 2026-11-29 Claude said
> Normal.dotm is the global template Word uses as the base for every new blank document. It stores default fonts, margins, styles, AutoText and macros. Word loads it every time it starts, and recreates it with defaults if it is renamed or deleted. Because it is macro-enabled (.dotm), it can carry VBA code that runs for every document.
>
> **SOC NOTE**: Attackers inject VBA (e.g. AutoOpen/AutoExec) into Normal.dotm for persistence that triggers whenever Word starts (MITRE ATT&CK T1137.001 Office Template Macros). Check its modification time against user activity, inspect for macros, and watch for non-Word processes writing to it.
>

# purpose

Normal.dotm is the global template for Word; every new blank document is based on it, and choosing **Set As Default** for fonts or paragraph settings updates it. If it becomes corrupted Word may crash; renaming it (for example to Normal.old) and restarting Word creates a fresh one with default settings. The user templates location can be customized under File > Options > Advanced > File Locations, and in enterprise environments it may be redirected by Group Policy, OneDrive sync or roaming profiles. In VBA, the `NormalTemplate` property returns the Normal template and `Options.DefaultFilePath(wdUserTemplatePath)` returns the user template folder.
