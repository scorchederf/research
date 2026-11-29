---
created: 2026-11-29
fullpath: 'C:\Windows\System32\com\dmp'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - com+
aliases:
  - dmp
  - COM+ dump directory
url:
  - https://learn.microsoft.com/windows/win32/api/comadmin/nf-comadmin-icomadmincatalog2-dumpapplicationinstance
  - https://learn.microsoft.com/troubleshoot/windows/win32/com-supports-collect-dump-file
  - https://learn.microsoft.com/windows/win32/cossdk/what-s-new-in-com--1-5
---

**fullpath**:C:\Windows\System32\com\dmp

# description

`%SystemRoot%\system32\com\dmp` is the default directory for COM+ process dump files. It is used by the COM+ process dump feature (introduced in COM+ 1.5), the `ICOMAdminCatalog2::DumpApplicationInstance` method and the COM+ AutoDump feature; dumps are analysed with the Debug Diagnostics Tool (DebugDiag).

## simple description

> ### 2026-11-29 Claude said
> This folder holds memory dump files that COM+ (Component Services) writes for its application host processes, usually dllhost.exe. Administrators or the system create them to troubleshoot hangs, crashes or slow COM+ components. The dumps capture the memory of the process at that moment, so they can be large and can contain sensitive data.
>
> **SOC NOTE**: Process memory dumps may contain credentials, tokens or secrets; unexpected .dmp files, or copying them off the host, may indicate credential access (MITRE ATT&CK T1003). Note that comsvcs.dll MiniDump abuse against LSASS usually writes to attacker-chosen paths, not here. Only administrators can read COM+ dump files (since Windows Server 2003).
>

# purpose

When `DumpApplicationInstance` is called with a NULL directory, the dump file of the application instance is placed in `%SystemRoot%\system32\com\dmp`. COM+ can also automatically dump (and optionally terminate) a process when a component's average call time exceeds `AverageCallThreshold`, configured under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\COM3\AutoDump` or per component under `HKEY_CLASSES_ROOT\AppId\{<YourAppID>}\AutoDump\{<YourCLSID>}`. The location and number of dumps are controlled by the **Image Dump Directory** and **Maximum Number of Dump Images** settings of each COM+ application, and **Enable Image Dump on Application Fault** dumps on unhandled exceptions. As of Windows Server 2003, only administrators have read access to COM+ dump files.

# common files found

| file | description |
| --- | --- |
| Dump file of a COM+ application instance | Full dump (default, `DumpType` 0) or minidump (`DumpType` 1) of a COM+ host process such as *Dllhost.exe*; full dumps are typically 10-50 MB. |
