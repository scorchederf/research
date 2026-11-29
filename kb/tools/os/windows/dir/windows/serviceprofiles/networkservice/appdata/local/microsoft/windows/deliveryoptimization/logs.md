---
created: 2026-11-29
fullpath: 'C:\Windows\ServiceProfiles\NetworkService\AppData\Local\Microsoft\Windows\DeliveryOptimization\Logs'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - log
aliases:
  - Logs
  - Delivery Optimization service log directory
url:
  - https://learn.microsoft.com/powershell/module/deliveryoptimization/get-deliveryoptimizationlog?view=windowsserver2025-ps
---

**fullpath**:C:\Windows\ServiceProfiles\NetworkService\AppData\Local\Microsoft\Windows\DeliveryOptimization\Logs

# description

The Delivery Optimization service log directory holds the event trace log (ETL) files written by the Delivery Optimization service (DoSvc), which Windows uses to download updates and apps, including from peers. The DeliveryOptimization PowerShell module reads these logs with `Get-DeliveryOptimizationLog` and summarizes them with `Get-DeliveryOptimizationLogAnalysis`.

## simple description

> ### 2026-11-29 Claude said
> This folder holds Delivery Optimization (DoSvc) trace logs. Delivery Optimization is the Windows service that downloads Windows Update, Store and some Microsoft 365/Intune content, optionally sharing pieces with other PCs on the LAN or internet. It runs as Network Service, so its logs live in that account's profile. The .etl files are binary and are best read with Get-DeliveryOptimizationLog.
>
> **SOC NOTE**: The logs show which URLs/content IDs were downloaded, from which peers (IP addresses) and when, which helps explain unexpected peer-to-peer traffic on port 7680 and confirm patch download timelines. Delivery Optimization has been abused as a download channel (BITS-like LOLBin behaviour, T1105/T1197-style), and its logs can corroborate odd downloads. Reading requires admin rights.
>

# purpose

- Default location read by `Get-DeliveryOptimizationLog` when **Path** is omitted ("the Delivery Optimization service log directory"); reading it requires administrator permissions and an elevated PowerShell session.
- Contains Delivery Optimization event trace log (ETL) files.

| usage | description |
| --- | --- |
| `Get-DeliveryOptimizationLog` | Read the default service log directory (elevated). |
| `Get-DeliveryOptimizationLog -Flush \| Set-Content -Path 'C:\Logs\DeliveryOptimization.txt'` | Flush buffered trace data and export entries as text. |
| `Get-DeliveryOptimizationLog -Path 'C:\Logs\DeliveryOptimization.etl'` | Read a saved ETL file. |
| `Get-DeliveryOptimizationLogAnalysis` | Summarize download and peering activity. |

# common files found

| file | description |
| --- | --- |
| `*.etl` | Delivery Optimization event trace log files (providers `Dosvc` and `Domgmt`). |
