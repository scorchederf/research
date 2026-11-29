---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-VHDMP-Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - vhd
aliases:
  - Microsoft-Windows-VHDMP-Operational.evtx
  - VHDMP log
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/virtualization/fail-to-manage-vhd-file
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-VHDMP-Operational.evtx

# description

Event log file for the operational channel of the VHD miniport driver (VHDMP.sys), which ships with Windows and handles virtual hard disk (VHD/VHDX) files. Learn refers to it as the VHDMP log, where surface (attach) failures for VHD files are recorded. Related components include FSDepends.sys and the Hyper-V Image Management Service.

## simple description

> ### 2026-11-29 Claude said
> This log records activity of the Windows driver that mounts virtual hard disk files (.vhd, .vhdx, and also .iso images). When someone double-clicks an ISO or VHD, or attaches one in Disk Management or Hyper-V, the events end up here. It shows which file was mounted or dismounted and when. It is useful for troubleshooting disk attach errors.
>
> **SOC NOTE**: Attackers often deliver payloads in ISO/IMG/VHD containers to evade Mark-of-the-Web (T1553.005). This log shows which container files a user mounted and when, with full paths, which is a strong initial-access artifact. Correlate with Explorer activity, Prefetch and new drive letters. Event IDs for surfacing and unsurfacing (for example 1, 2, 12, 22, 23, 25 per community references) carry the VHD path.
>

# purpose

Learn shows Event ID 3 logged in the VHDMP log when a VHD fails to surface, for example `Failed to surface VHD <path>. Error Status: 0xC0000061`. This happens alongside the error "A Virtual Disk Provider for the specified file was not found". The cause is a timing issue between FSDepends.sys and VHDMP.sys when some backup programs load tape drivers. The workaround is setting `HKLM\SYSTEM\CurrentControlSet\Services\FsDepends` `Start` to 0 (Boot).


