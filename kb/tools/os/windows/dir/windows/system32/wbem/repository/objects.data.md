---
created: 2026-11-29
fullpath: 'C:\Windows\System32\wbem\Repository\OBJECTS.DATA'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - wmi
aliases:
  - OBJECTS.DATA
  - WMI repository
  - CIM repository
url:
  - https://learn.microsoft.com/windows/win32/wmisdk/winmgmt
  - https://learn.microsoft.com/windows/win32/wmisdk/wmi-architecture
  - https://learn.microsoft.com/troubleshoot/windows-server/system-management-components/scenario-guide-troubleshoot-wmi-performance-issues
  - https://learn.microsoft.com/windows/win32/wmisdk/registry-key-for-repository-configuration
---

**fullpath**:C:\Windows\System32\wbem\Repository\OBJECTS.DATA

# description

OBJECTS.DATA is one of the files in `%windir%\System32\wbem\Repository`, the WMI (CIM) repository maintained by the Winmgmt service. Microsoft Learn describes the repository as a collection of files in the Repository folder that work together as a database, without documenting OBJECTS.DATA individually. The repository is managed with `winmgmt.exe`.

## simple description

> ### 2026-11-29 Claude said
> OBJECTS.DATA is the main data file of the WMI repository, the database where Windows stores WMI class definitions and static instances. It sits alongside index and mapping files in the same folder. Windows manages it through the WMI service; you should not edit or delete it by hand.
>
> **SOC NOTE**: WMI event subscription persistence (__EventFilter, CommandLineEventConsumer, __FilterToConsumerBinding; MITRE ATT&CK T1546.003) is stored in this file, even after the attacker's MOF or script is deleted. Forensic parsers can carve consumers and filters from OBJECTS.DATA, including deleted records. Also check WMI-Activity/Operational event 5861 for new permanent subscriptions.
>

# purpose

Part of the WMI repository, which stores static data about objects such as provider-defined classes; WMI gets most data dynamically from providers. The repository is organized by namespaces (for example root\cimv2, root\subscription). A healthy server repository is often a few hundred MB to 1.5 GB; abnormal growth (often from RSoP logging or monitoring tools like Configuration Manager) indicates a bloated repository. Microsoft warns not to delete the repository as a first troubleshooting step. Windows 7 and later auto-restore a corrupted repository from backup unless `AutoRestoreEnabled` under `HKLM\SOFTWARE\Microsoft\WBEM\CIMOM` is 0.


