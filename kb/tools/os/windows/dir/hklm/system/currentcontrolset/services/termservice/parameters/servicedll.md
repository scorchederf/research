---
created: 2026-11-29
fullpath: 'HKLM\SYSTEM\CurrentControlSet\Services\TermService\Parameters\ServiceDll'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - registry
  - rdp
aliases:
  - ServiceDll
  - TermService
url:
  - https://learn.microsoft.com/windows-hardware/drivers/install/hklm-system-currentcontrolset-services-registry-tree
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/serial-console-cmd-ps-commands
---

**fullpath**:HKLM\SYSTEM\CurrentControlSet\Services\TermService\Parameters\ServiceDll

# description

ServiceDll under the TermService (Remote Desktop Services) service's Parameters key names the DLL that implements the service inside a shared svchost process. Learn documents the Services tree and its Parameters subkey (driver/service-specific data) and how to manage TermService with `sc` and `net`, but does not document the ServiceDll value for TermService specifically.

## simple description

> ### 2026-11-29 Claude said
> TermService is the Remote Desktop Services service, hosted in svchost.exe. Its ServiceDll value (REG_EXPAND_SZ) tells svchost which DLL to load, by default %SystemRoot%\System32\termsrv.dll. Changing it changes the code that runs whenever RDP is serviced.
>
> **SOC NOTE**: A known persistence and RDP-patching location: attackers point ServiceDll at a malicious DLL (T1543.003 / T1574) or use RDP Wrapper-style DLLs to allow concurrent sessions (T1021.001). Any value other than %SystemRoot%\System32\termsrv.dll is suspicious; watch Sysmon Event ID 13 and 4657 audits on this path and verify the loaded DLL signature.
>

# purpose

- `Parameters` is a subkey of a service key used to store service/driver-specific data (from the HKLM\SYSTEM\CurrentControlSet\Services registry tree page).
- Per-value description of `ServiceDll`: _Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# hive

| property | value |
| --- | --- |
| hive | HKLM |
| scope | machine-wide |

# values

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# subkeys

_Not documented on Microsoft Learn at 2026/11/29 02:34 UTC_

# query

| usage | description |
| --- | --- |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services\TermService\Parameters\ServiceDll"` | List the key's values. |
| `sc qc termservice` | View the TermService configuration and logon account. |
| `sc query termservice` | View the TermService service state. |
