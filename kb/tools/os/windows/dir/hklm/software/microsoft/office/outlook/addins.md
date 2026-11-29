---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Microsoft\Office\Outlook\Addins'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - office
  - outlook
aliases:
  - Outlook Addins
url:
  - https://learn.microsoft.com/microsoft-365-apps/outlook/get-started/create-add-in-inventory
  - https://learn.microsoft.com/troubleshoot/outlook/deployment/cannot-publish-form
  - https://learn.microsoft.com/troubleshoot/outlook/user-interface/compact-navigation-options-not-saved
  - https://learn.microsoft.com/troubleshoot/outlook/user-interface/skype-meeting-control-is-not-displayed
  - https://learn.microsoft.com/troubleshoot/outlook/user-interface/event-4096-is-logged-if-warmup-set-for-vsto-add-ins
  - https://learn.microsoft.com/windows/win32/sysinfo/registry-hives
---

**fullpath**:HKLM\SOFTWARE\Microsoft\Office\Outlook\Addins

# description

Machine-wide registration key for classic Outlook COM and VSTO add-ins; each add-in has a subkey named after its ProgID with a LoadBehavior value. Per-user add-ins are registered under the matching HKCU key, 32-bit Office on 64-bit Windows uses the Wow6432Node path, and Click-to-Run installs may use the ClickToRun\Registry\Machine virtualized path.

## simple description

> ### 2026-11-29 Claude said
> This key lists COM/VSTO add-ins that classic Outlook loads for every user on the machine. Each subkey (the add-in's ProgID) has values such as `LoadBehavior`, `FriendlyName`, `Description` and, for VSTO add-ins, `Manifest`. Outlook reads it at startup and loads add-ins marked to load at startup. Writing here requires administrator rights.
>
> **SOC NOTE**: Registering a malicious COM add-in here gives persistence that runs inside outlook.exe every time Outlook starts and can access mail (T1137.006 Office Application Startup: Add-ins). Baseline subkeys, check the referenced CLSID's InprocServer32 DLL or VSTO manifest path and signature, and review HKCU and Wow6432Node equivalents too.
>

# purpose

Per Learn, add-in load behavior is controlled with the `LoadBehavior` value under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office\Outlook\Addins\<AddinName>`; administrators can set it to 0 to disable non-Microsoft add-ins during troubleshooting or to validate an add-in inventory before moving to new Outlook. Some add-ins load from the HKLM hive rather than HKCU, and 32-bit Outlook on 64-bit Windows uses `HKEY_LOCAL_MACHINE\Software\Wow6432Node\Microsoft\Office\Outlook\Addins`.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |
| backing file | Software, Software.log, Software.sav (in %SystemRoot%\System32\Config) |

# values

| value name | type | description |
| --- | --- | --- |
| `LoadBehavior` | REG_DWORD | Set in each add-in subkey: 0 = disabled, 2 = load on demand (not loaded at startup), 3 = load at startup. |
| `RequireShutdownNotification` | REG_DWORD | Set in an add-in subkey to 1 to give the add-in shutdown notifications (used as a workaround for Compact Navigation settings not being saved). |
| `Warmup` | REG_DWORD | Optional for VSTO add-ins; 1 loads the .NET Framework and VSTO runtime before the add-in to reduce load time. Used with LoadBehavior. |

# subkeys

| subkey | description |
| --- | --- |
| `UcAddin.LyncAddin.1` | Skype Meeting Add-in for Microsoft Office 2016; LoadBehavior should be 3 for it to appear. |

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Microsoft\Office\Outlook\Addins"` | List the key's values. |
| `reg query "HKLM\SOFTWARE\Microsoft\Office\Outlook\Addins" /s /v LoadBehavior` | List the LoadBehavior value of every registered add-in. |
