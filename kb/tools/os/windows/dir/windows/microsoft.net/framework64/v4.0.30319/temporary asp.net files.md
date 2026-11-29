---
created: 2026-11-29
fullpath: 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - aspnet
  - iis
aliases:
  - Temporary ASP.NET Files
  - ASP.NET temporary compilation directory
url:
  - https://learn.microsoft.com/iis/manage/creating-websites/provisioning-iis-7-sites-for-shared-hosting
  - https://learn.microsoft.com/troubleshoot/developer/webapps/aspnet/configuration/exclude-folders-antivirus-scanning
  - https://learn.microsoft.com/aspnet/web-forms/overview/older-versions-getting-started/deploying-web-site-projects/determining-what-files-need-to-be-deployed-cs
  - https://learn.microsoft.com/dotnet/framework/wcf/feature-details/internet-information-services-hosting-best-practices
  - https://learn.microsoft.com/iis/application-frameworks/scenario-build-an-aspnet-website-on-iis/configuring-step-2-configure-asp-net-settings
---

**fullpath**:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files

# description

The default temporary compilation directory used by ASP.NET (.NET Framework 4.x, 64-bit) for files it generates when compiling web applications automatically. It is part of the .NET Framework and is shared by all IIS application pools unless a different location is set with the `tempDirectory` attribute of the `<compilation>` element (for example with `appcmd set config /section:compilation /tempDirectory:`).

## simple description

> ### 2026-11-29 Claude said
> When an ASP.NET website runs on IIS, its pages and code are compiled on the fly the first time they are requested. The compiled DLLs and supporting files are stored in this folder, in subfolders per application with random-looking names. The folder can grow large and is safe to clear when IIS is stopped, because ASP.NET recompiles on demand. The 64-bit Framework64 copy is used by 64-bit application pools.
>
> **SOC NOTE**: Web shells written as .aspx files get compiled here, so new App_Web_*.dll assemblies with timestamps matching suspicious requests are strong evidence of web shell execution (T1505.003), even if the original .aspx was deleted. Attackers have also used this folder to drop or hide payloads and for ViewState deserialization exploitation artifacts. Collect it alongside IIS logs and w3wp.exe child-process telemetry.

# purpose

Holds the auto-generated assemblies and temporary files ASP.NET produces during automatic (on-demand) compilation of pages and code. Learn notes the folder is shared between all application pools, so hosts with mutually untrusted pools should configure a separate compilation directory per pool, and that the `hash.web` file in its hash subdirectory is monitored by ASP.NET; the folder should be excluded from antivirus scanning to avoid AppDomain unloads.

# common files found

| file | description |
| --- | --- |
| `hash\hash.web` | File in the hash subdirectory monitored to keep the ClientBuildManager and runtime BuildManager in sync. |
| Auto-generated assemblies (`.dll`) | Compiled output of automatically compiled pages and code. |
