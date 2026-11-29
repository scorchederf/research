---
created: 2026-11-29
fullpath: 'C:\Windows\System32\config\COMPONENTS'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - hive
  - servicing
aliases:
  - COMPONENTS
  - COMPONENTS registry hive
url:
  - https://learn.microsoft.com/answers/a/12842133
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/manage-the-component-store?view=windows-11
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:C:\Windows\System32\config\COMPONENTS

# description

Registry hive file that the Windows servicing stack relies on to track the Windows Component Store (WinSxS). It lives in %SystemRoot%\System32\config alongside the other hive files and can be loaded offline with `reg load`. If it is corrupt, Windows Update, DISM and feature/role installs fail.

## simple description

> ### 2026-11-29 Claude said
> COMPONENTS is a registry hive file that is not loaded at boot like SYSTEM or SOFTWARE; Windows loads it on demand (as HKLM\COMPONENTS) when the servicing stack (TrustedInstaller, DISM, Windows Update, CBS) needs it. It holds the catalogue of installed components, their versions and package relationships for the WinSxS component store. It is usually large and changes whenever updates or features are installed or removed. Corruption shows up as DISM/SFC or update failures.
>
> **SOC NOTE**: Low direct attacker value, but forensically it records servicing history (installed packages/updates and their timestamps), which helps confirm patch level at the time of compromise or detect tampering with the servicing stack. Hive files in System32\config can be copied from Volume Shadow Copies; attackers targeting credentials go for SAM/SECURITY/SYSTEM in the same folder (T1003.002), so access to this folder by unusual processes deserves scrutiny.
>

# purpose

Per Learn (Microsoft Q&A), the COMPONENTS hive is what the servicing stack relies on; when it is corrupt, Windows Update, DISM and feature/role installs keep failing, and in-OS tools (SFC, DISM) cannot repair it because they depend on the same hive. Repair is done from outside the OS by restoring the hive files as a set from a backup, snapshot or VSS shadow copy, or by an in-place upgrade. The Component Store it supports (C:\Windows\WinSxS) tracks and services all OS components (files, directories, registry keys, services) grouped into packages used by Windows Update and DISM. Like other hives in %SystemRoot%\System32\Config, a file with no extension is a complete copy of the hive data, with .log files holding transaction logs.

# common files found

| file | description |
| --- | --- |
| `COMPONENTS` | Complete copy of the hive data. |
| `COMPONENTS.LOG1` / `COMPONENTS.LOG2` | Transaction logs of changes to the hive (.log files). |
