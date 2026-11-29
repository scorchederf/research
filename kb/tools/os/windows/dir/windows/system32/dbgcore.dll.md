---
created: 2026-11-29
fullpath: 'C:\Windows\System32\dbgcore.dll'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - dll
  - debugging
  - minidump
aliases:
  - dbgcore.dll
  - Dbgcore.dll
url:
  - https://learn.microsoft.com/windows/win32/api/minidumpapiset/nf-minidumpapiset-minidumpwritedump
  - https://learn.microsoft.com/windows/win32/api/minidumpapiset/nf-minidumpapiset-minidumpreaddumpstream
---

**fullpath**:C:\Windows\System32\dbgcore.dll

# description

Dbgcore.dll is a Windows system DLL that, together with Dbghelp.dll, implements the minidump API declared in minidumpapiset.h (include Dbghelp.h, library Dbghelp.lib). Learn lists it as the DLL and redistributable for functions such as **MiniDumpWriteDump** and **MiniDumpReadDumpStream**.

## simple description

> ### 2026-11-29 Claude said
> dbgcore.dll is the Windows core debugging library that knows how to write and read minidump (.dmp) files. Programs like Task Manager, Windows Error Reporting and many crash reporters call its MiniDumpWriteDump function to snapshot a process's memory. It lives in System32 and is a normal part of every Windows install. On its own it does nothing; it is loaded by other processes.
>
> **SOC NOTE**: MiniDumpWriteDump in dbgcore.dll/dbghelp.dll is a classic way to dump LSASS memory for credential theft (MITRE T1003.001), used by tools such as comsvcs.dll MiniDump, ProcDump-style tooling and custom malware. Alert on unusual processes loading dbgcore.dll/dbghelp.dll and opening a handle to lsass.exe (Sysmon Event ID 7 image load, Event ID 10 process access), and on .dmp files written to unusual paths. A dbgcore.dll outside System32/SysWOW64 may indicate DLL search-order hijacking (T1574.001).
>

# purpose

Provides the minidump functions. **MiniDumpWriteDump** writes user-mode minidump information for a process to a file; Learn recommends calling it from a separate process rather than from within the target process (to avoid loader deadlocks), and notes all DbgHelp functions are single threaded and need synchronized calls. **MiniDumpReadDumpStream** reads a stream (a block of data of a MINIDUMP_STREAM_TYPE) from a user-mode minidump file mapped with MapViewOfFile.
