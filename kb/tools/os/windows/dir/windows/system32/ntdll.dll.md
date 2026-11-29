---
created: 2026-11-29
fullpath: 'C:\Windows\System32\ntdll.dll'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - dll
aliases:
  - ntdll.dll
  - NTDLL.DLL
url:
  - https://learn.microsoft.com/windows-hardware/drivers/kernel/libraries-and-headers
  - https://learn.microsoft.com/windows-hardware/drivers/kernel/using-nt-and-zw-versions-of-the-native-system-services-routines
  - https://learn.microsoft.com/sysinternals/resources/inside-native-applications
  - https://learn.microsoft.com/uwp/win32-and-com/win32-apis
---

**fullpath**:C:\Windows\System32\ntdll.dll

# description

The NT native API export library. User-mode applications reach the native system services (`Nt*` and `Zw*` routines) through entry points in Ntdll.dll, which convert the calls into system calls trapped to kernel mode. It ships with every Windows installation; developers link to it through the Ntdll.lib stub library in the WDK, and its kernel-mode counterpart is Ntoskrnl.exe.

## simple description

> ### 2026-11-29 Claude said
> ntdll.dll is the lowest-level user-mode library in Windows and is loaded into every process, even before kernel32.dll. It contains the system call stubs that move execution from user mode into the kernel, plus the process loader, heap manager and many Rtl helper functions. Normal programs call Win32 APIs, which in turn call ntdll. A legitimate copy lives only in System32 (64-bit) and SysWOW64 (32-bit).
>
> **SOC NOTE**: Because EDRs hook ntdll functions, attackers unhook it by mapping a clean copy from disk or KnownDlls, use direct/indirect syscalls, or patch functions like EtwEventWrite and AmsiScanBuffer (T1562.001, T1106 Native API, T1055 injection). Alerts for ntdll.dll loaded from a non-system path, a second ntdll image mapped in a process, or modified ntdll .text sections are high-value. Native-API-only programs like autochk run before Win32 starts (BootExecute persistence, T1547.001).

# purpose

Provides the runtime environment for native applications and the user-mode entry points for native system services. Learn describes it as the export library hosting functions such as `RtlCreateHeap`, `RtlAllocateHeap`, `RtlFreeHeap`, `NtDisplayString` and `NtProcessTerminate` used by native applications (for example autochk and CSRSS.EXE), and lists documented exports such as the `RtlIpv4*`, `RtlIpv6*` and `RtlEthernet*` address-string conversion functions. For user-mode calls the `Nt` and `Zw` versions behave identically, and a user-mode application cannot call entry points in Ntoskrnl.exe.
