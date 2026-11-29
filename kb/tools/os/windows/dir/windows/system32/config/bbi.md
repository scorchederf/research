---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\BBI'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - registry-hive
aliases:
  - BBI
url:
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:C:\Windows\System32\config\BBI

# description

`BBI` is a file without an extension in `%SystemRoot%\System32\Config`, the directory Microsoft Learn identifies as holding most of the supporting files for registry hives. Microsoft Learn does not document the BBI file specifically.

## simple description

> ### 2026-11-29 Claude said
> BBI is a small registry hive file found next to SYSTEM, SOFTWARE and SAM in the config folder on Windows 8 and later. It is commonly linked to boot/background information ("Background Broker Infrastructure" / boot performance data) and is loaded by the system as `\REGISTRY\MACHINE\BBI`, visible in the `hivelist` key. It has matching `.LOG1`/`.LOG2` transaction logs. It holds little that users or admins ever edit.
>
> **SOC NOTE**: Low forensic value on its own, but it is part of the hive set collected in triage (KAPE/registry collection). A missing or modified BBI alongside other hive tampering, or offline copies of the config folder (e.g. via shadow copies), can indicate credential-dumping attempts that target the whole config directory (T1003.002).
> _Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
>

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:37 UTC_
