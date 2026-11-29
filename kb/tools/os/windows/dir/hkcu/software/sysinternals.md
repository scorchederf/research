---
created: 2026-11-29
fullpath: 'HKCU\Software\Sysinternals'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - sysinternals
aliases:
  - Sysinternals
url:
---

**fullpath**:HKCU\Software\Sysinternals

# description

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

## simple description

> ### 2026-11-29 Claude said
> Sysinternals tools (PsExec, Procmon, Autoruns, etc.) create a subkey here per tool, such as HKCU\Software\Sysinternals\PsExec, the first time a user runs them. Each subkey usually holds an EulaAccepted DWORD set to 1 when the license was accepted (interactively or with -accepteula), plus tool settings.
>
> **SOC NOTE**: Strong evidence of tool execution by that user even if the binary was renamed or deleted (T1569.002 PsExec, T1003 ProcDump against LSASS, T1219). Key LastWrite time approximates first/last use. On remote PsExec targets, look in the context of the account used; renamed attacker binaries still write the original tool name here.
>
> _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# purpose

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# hive

| property | value |
| --- | --- |
| hive | HKCU |
| scope | per-user |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKCU\Software\Sysinternals"` | List the key's values. |
