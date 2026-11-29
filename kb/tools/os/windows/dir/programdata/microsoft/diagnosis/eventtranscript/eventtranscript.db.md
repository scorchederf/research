---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Diagnosis\EventTranscript\EventTranscript.db'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - telemetry
  - diagnostic-data
aliases:
  - EventTranscript.db
  - Diagnostic Data Viewer event store
url:
  - https://learn.microsoft.com/windows/privacy/diagnostic-data-viewer-overview
  - https://learn.microsoft.com/windows/win32/api/diagnosticdataquerytypes/ns-diagnosticdataquerytypes-diagnostic_data_event_transcript_configuration
---

**fullpath**:C:\ProgramData\Microsoft\Diagnosis\EventTranscript\EventTranscript.db

# description

Local store behind the Windows event transcript used by the Diagnostic Data Viewer, which ships with Windows 10 version 1803 and later and Windows 11. It holds a local copy of the Windows diagnostic data events sent to Microsoft while data viewing is turned on. The data can be read with the Diagnostic Data Viewer app or the `Microsoft.DiagnosticDataViewer` PowerShell module. Learn describes the event transcript and its settings but does not name this file.

## simple description

> ### 2026-11-29 Claude said
> EventTranscript.db is a SQLite database where Windows keeps a local copy of the telemetry (diagnostic data) events it sends to Microsoft. It only fills up when 'View diagnostic data' / the Diagnostic Data Viewer is turned on. By default it keeps up to about 1 GB or 30 days of events. Each event is a JSON record with a timestamp and details such as app usage, device information and software inventory.
>
> **SOC NOTE**: When it is present, this database can be very valuable for forensics. Events can show application execution, installed or removed software, Wi-Fi and device connections and browser activity, sometimes after other artifacts have been cleared. Attackers rarely clear it, but disabling diagnostic data viewing deletes it, so its absence or a recent deletion can be a sign of anti-forensics (T1070). Parse it offline with SQLite tooling.
>

# purpose

Learn says that turning on data viewing makes Windows store your device's diagnostic data until you turn it off. Turning it off stops that collection and clears the existing diagnostic data from the device. By default this uses up to 1 GB or 30 days of data, whichever comes first, and the oldest data is dropped first. The average device generates about 6 MB of Windows diagnostic data per day. The transcript configuration (`hoursOfHistoryToKeep`, `maxStoreMegabytes`) can be changed with `Set-DiagnosticStoreCapacity` or the `DdqSetTranscriptConfiguration` API.


