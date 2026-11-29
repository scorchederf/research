---
created: 2026-11-29
fullpath: 'C:\Windows\SoftwareDistribution\DataStore\DataStore.edb'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - windows-update
aliases:
  - DataStore.edb
  - Datastore
url:
  - https://learn.microsoft.com/windows/deployment/update/windows-update-logs
  - https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-exclusions-overview
  - https://learn.microsoft.com/troubleshoot/windows-client/installing-updates-features-roles/additional-resources-for-windows-update
  - https://learn.microsoft.com/windows/deployment/update/windows-update-error-reference
---

**fullpath**:C:\Windows\SoftwareDistribution\DataStore\DataStore.edb

# description

DataStore.edb is the Windows Update client's local cache of update information (the Datastore), used by the Windows Update Agent. Related files in the same folder include `edb.chk`, `edb*.log`, `*.jrs` and `tmp.edb`.

## simple description

> ### 2026-11-29 Claude said
> DataStore.edb is an ESE (JET Blue) database that the Windows Update service uses to remember which updates it has seen, downloaded and installed, with their history. It is managed by the wuauserv service and can grow large. Resetting Windows Update typically means renaming the DataStore folder so the database is rebuilt.
>
> **SOC NOTE**: A forensic source for update/patch history with timestamps, helping establish whether a host was vulnerable at a given time. Deleting or resetting it can hide update history; tampering with Windows Update to block patches is defense evasion (MITRE ATT&CK T1562.001). Parse offline with ESE tools (e.g. esedbexport).
>

# purpose

The Windows Update client issues Local IDs to updates received from a service and stores them in its local update info cache, the Datastore; the local IDs a client uses can be found in `%WINDIR%\SoftwareDistribution\Datastore\Datastore.edb`. The DataStore component (DTASTOR) handles database transactions and caches update data locally, and Data Store errors are reported as `0x80248xxx` codes (for example `0x8024800F WU_E_DS_STOREFILELOCKED`). Microsoft Defender Antivirus has a built-in exclusion for this file. To reset Windows Update components, stop BITS, wuauserv and cryptsvc and rename the DataStore folder (for example `Ren %Systemroot%\SoftwareDistribution\DataStore DataStore.bak`).
