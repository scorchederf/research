---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-CertificateServicesClient-Lifecycle-System%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - eventlog
  - certificates
aliases:
  - Microsoft-Windows-CertificateServicesClient-Lifecycle-System%4Operational.evtx
  - Certificate Services Lifecycle Notifications
url:
  - https://learn.microsoft.com/iis/get-started/whats-new-in-iis-85/certificate-rebind-in-iis85
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-CertificateServicesClient-Lifecycle-System%4Operational.evtx

# description

Event log file for the machine (System) channel of Certificate Services Lifecycle Notifications, a helper mechanism introduced in Windows 8 and Windows Server 2012. It records a system event whenever a certificate-related action takes place, such as a new certificate being installed, an existing certificate expiring or nearing expiry, or a certificate being renewed. IIS Certificate Rebind and custom Task Scheduler triggers consume these events.

## simple description

> ### 2026-11-29 Claude said
> This file stores the "certificate lifecycle" events for certificates in the computer (LocalMachine) certificate store. Windows writes an entry when a machine certificate is added, deleted, renewed/replaced, or is about to expire or has expired. Admins use it to see when autoenrollment renewed a certificate and what the old and new thumbprints were. A sibling log (CertificateServicesClient-Lifecycle-User) tracks the same actions for user certificates.
>
> **SOC NOTE**: Useful for spotting unexpected certificate installs or replacements on servers (e.g. a rogue certificate added for TLS interception, code signing or AD CS abuse such as ESC-style certificate theft/persistence, MITRE T1649 / T1553.004). Event IDs commonly seen: 1001 (certificate replaced/renewed), 1006 (new certificate installed), 1004/1007 (deleted/exported variants by build). Correlate thumbprints with CertificateServicesClient-CertEnroll and Security 4886/4887 on the CA. Rarely forwarded by default, so collect it explicitly.
>

# purpose

Persists the events produced by Certificate Services Lifecycle Notifications. Per Learn, the mechanism creates a system event whenever a new certificate is installed, an existing certificate expires or is about to expire, or a certificate is renewed. Event ID 1001 is the certificate-renewal event; IIS 8.5+ Certificate Rebind registers a scheduled task under Task Scheduler Library > Microsoft > Windows > CertificateServicesClient that triggers on event 1001 and runs appcmd.exe with the old and new thumbprints to rebind HTTPS sites. Administrators can also build custom Task Scheduler triggers on these events.
