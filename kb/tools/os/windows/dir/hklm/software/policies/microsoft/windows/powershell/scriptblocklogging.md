---
created: 2026-11-29
fullpath: 'HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
generator:
  - claude
  - microsoftlearn
tags:
  - registry
  - powershell
  - logging
  - group-policy
aliases:
  - ScriptBlockLogging
  - Turn on PowerShell Script Block Logging
  - TurnOnPowerShellScriptBlockLogging
url:
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-windowspowershell
  - https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_group_policy_settings?view=powershell-7.6
  - https://learn.microsoft.com/azure/governance/policy/samples/guest-configuration-baseline-windows
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/debug-customscriptextension-runcommand-scripts
---

**fullpath**:HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging

# description

Policy registry key behind the Group Policy setting **Turn on PowerShell Script Block Logging** (Administrative Templates > Windows Components > Windows PowerShell, ADMX file `PowerShellExecutionPolicy.admx`). When enabled, Windows PowerShell records the content of all script blocks it processes to the Microsoft-Windows-PowerShell/Operational event log. It can also be set through the Policy CSP `WindowsPowerShell/TurnOnPowerShellScriptBlockLogging`; PowerShell 7 uses the separate `PowerShellCore\ScriptBlockLogging` key.

## simple description

> ### 2026-11-29 Claude said
> This registry key holds the policy that turns on PowerShell Script Block Logging. When it is on, every block of PowerShell code that runs (typed, scripted, or decoded at runtime) is written to the PowerShell Operational event log. That includes code that was obfuscated or Base64-encoded, because PowerShell logs it after deobfuscation. It is one of the most valuable logging sources for spotting malicious PowerShell.
>
> **SOC NOTE**: Look for Event ID 4104 (script block text) and 4105/4106 (invocation start/stop) in Microsoft-Windows-PowerShell/Operational. Attackers may set `EnableScriptBlockLogging` to 0 or delete this key to blind defenders (MITRE ATT&CK T1562.002 / T1562.001 Impair Defenses); monitor registry changes here (Sysmon Event 13, Security 4657). PowerShell auto-logs "suspicious" blocks as Warning 4104 even when this policy is off.
>

# purpose

Stores the script block logging policy for Windows PowerShell. If enabled, PowerShell logs the processing of commands, script blocks, functions and scripts, whether invoked interactively or through automation; if disabled, script input isn't logged. Enabling invocation logging additionally logs start/stop events and generates a high volume of events. The policy exists under both Computer and User Configuration; the computer setting takes precedence. The Windows security baseline (CIS 18.9.100.1) expects `EnableScriptBlockLogging` = 1. Microsoft recommends enabling Protected Event Logging when using script block logging for anything other than diagnostics.

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide (a User Configuration equivalent also exists; the Computer Configuration setting takes precedence) |

# values

| value name | type | description |
| --- | --- | --- |
| `EnableScriptBlockLogging` | REG_DWORD | 1 enables logging of all PowerShell script input to the Microsoft-Windows-PowerShell/Operational log; 0 disables it. |
| `EnableScriptBlockInvocationLogging` | REG_DWORD | Enables logging of script block invocation start and stop events (high volume). |

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging"` | List the key's values. |
| `reg add "HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v "EnableScriptBlockLogging" /t REG_DWORD /d 1 /f` | Turn on script block logging. |
| `reg add "HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging" /v "EnableScriptBlockLogging" /t REG_DWORD /d 0 /f` | Turn off script block logging. |
