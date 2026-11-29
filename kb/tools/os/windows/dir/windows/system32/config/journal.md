---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\Journal'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - registry
aliases:
  - Journal
url: []
---

**fullpath**:C:\Windows\System32\config\Journal

# description

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

## simple description

> ### 2026-11-29 Claude said
> This folder sits inside the System32\config directory, where Windows stores its registry hive files (SYSTEM, SOFTWARE, SAM, SECURITY). The Journal subfolder is believed to relate to registry/configuration transaction journaling used by the operating system. It is managed only by the system and is usually empty or contains small files. Administrators normally never modify it.
>
> **SOC NOTE**: The parent config folder is a prime forensic source (registry hives, transaction .LOG1/.LOG2 files); attackers dumping hives (MITRE ATT&CK T1003.002 SAM, T1003.004 LSA secrets) target that folder. Unusual files in Journal are worth noting but no specific attack use is commonly known.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_

