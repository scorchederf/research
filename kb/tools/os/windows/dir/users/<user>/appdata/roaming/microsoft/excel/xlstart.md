---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Roaming\Microsoft\Excel\XLSTART'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - office
  - excel
  - directory
aliases:
  - XLSTART
  - XLStart
  - User startup
url:
  - https://learn.microsoft.com/troubleshoot/microsoft-365-apps/excel/files-open-automatically
  - https://learn.microsoft.com/microsoft-365-apps/security/trusted-locations
  - https://learn.microsoft.com/office/vba/api/excel.application.startuppath
---

**fullpath**:C:\Users\<user>\AppData\Roaming\Microsoft\Excel\XLSTART

# description

The per-user Excel startup folder in Microsoft 365 Apps / Office. Every file in XLStart is opened automatically when Excel starts, regardless of file type. It is a default Excel Trusted Location ("User startup"), with subfolders not trusted; the startup path is exposed to VBA through Application.StartupPath.

## simple description

> ### 2026-11-29 Claude said
> XLSTART is a folder Excel checks every time it starts; any workbook or add-in placed there opens automatically. The user's Personal Macro Workbook (`PERSONAL.XLSB`) usually lives here. Because it is a Trusted Location, macros in files here run without the usual security prompt. Any user can write to their own copy of this folder.
>
> **SOC NOTE**: Classic Office persistence: dropping a macro workbook or .xlam/.xll here runs code every time Excel opens (T1137 Office Application Startup, T1137.006 Add-ins) and bypasses macro warnings because it is trusted. Review new or modified files here, especially PERSONAL.XLSB changes, and correlate with Excel spawning child processes.
>

# purpose

Per Learn, when Excel starts all files in the XLStart folder are opened automatically, as are files in any alternative startup folder (File > Options > Advanced > "At startup, open all files in"). Invalid files or files on slow network drives can make Excel hang at startup. Excel can be started without startup folders using `excel.exe /safe`, or `excel.exe /automation` to skip automatically opened files and auto-run macros. The Trusted Locations documentation lists `Users\user_name\Appdata\Roaming\Microsoft\Excel\XLSTART` as the default "User startup" trusted location, with subfolders disallowed.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:33 UTC_
