---
created: 2026-11-29
fullpath: 'HKCU\Software\Microsoft\Office\16.0\Outlook\Security'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - outlook
  - office
aliases:
  - 'Security'
  - 'Outlook Security'
url:
  - https://learn.microsoft.com/microsoft-365-apps/outlook/email-security/block-additional-attachment-file-name-extensions
  - https://learn.microsoft.com/troubleshoot/outlook/security/outlook-warning-dialog-when-sending-smime-messages
  - https://learn.microsoft.com/troubleshoot/outlook/security/results-for-advanced-diagnostic-indicate-offline-scan-was-forced
  - https://learn.microsoft.com/troubleshoot/outlook/security/a-program-is-trying-to-send-an-email-message-on-your-behalf
---

**fullpath**:HKCU\Software\Microsoft\Office\16.0\Outlook\Security

# description

This per-user key holds Outlook security preferences for Office 16.0 (Outlook 2016, 2019, LTSC 2021 and Microsoft 365). Policy-enforced equivalents live under `HKEY_CURRENT_USER\Software\Policies\Microsoft\Office\16.0\Outlook\Security`, and machine-wide programmatic access settings under `HKLM\SOFTWARE\Microsoft\Office\16.0\Outlook\Security`.

## simple description

> ### 2026-11-29 Claude said
> This registry key stores a user's Outlook security settings, such as which attachment types are blocked and how S/MIME warnings behave. Outlook reads it at startup. Admins usually set these through Group Policy (under the Policies branch), which overrides the user key.
>
> **SOC NOTE**: Attackers or users can weaken mail defenses here, e.g. `Level1Remove` to unblock dangerous attachment types (.exe, .hta) enabling phishing payloads (MITRE ATT&CK T1566.001, T1562.001), or adjust programmatic access to let malware send mail/harvest contacts. Monitor writes to this key (Sysmon 13) and compare against GPO baselines.
>

# purpose

Stores user-level Outlook security preferences, including extra attachment extensions to block in non-Exchange environments and suppression of specific S/MIME encryption warnings.

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |

# values

| value name | type | description |
| --- | --- | --- |
| `Level1Add` | REG_SZ (String) | Semicolon-separated list of extra attachment file name extensions to block, e.g. `.zip; .gif`. |
| `SkipProblemsDialogForDhCertMismatch` | DWORD | `1` suppresses the false-positive "Conflicting or unsupported encryption" warning (Outlook for Microsoft 365 16.0.18227.20000+). |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Microsoft\Office\16.0\Outlook\Security"` | List the key's values. |
| `reg query "HKCU\Software\Policies\Microsoft\Office\16.0\Outlook\Security"` | List policy-enforced Outlook security values (e.g. `AdminSecurityMode`). |
