---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-WebAuthN%4Operational.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - eventlog
  - fido2
aliases:
  - Microsoft-Windows-WebAuthN%4Operational.evtx
  - Microsoft-Windows-WebAuthN/Operational
url:
  - https://learn.microsoft.com/entra/identity/authentication/howto-authentication-passwordless-troubleshoot
  - https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/webauthn-apis
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-WebAuthN%4Operational.evtx

# description

Event log file for the Windows WebAuthN Operational channel, which records activity of the Windows WebAuthn platform APIs used for FIDO2 security keys and passkeys. Microsoft Learn lists it, together with the AAD and HelloForBusiness Operational logs, among the logs collected when troubleshooting FIDO2 security key sign-in on Windows.

## simple description

> ### 2026-11-29 Claude said
> Windows has a built-in WebAuthn API that browsers and apps use to talk to FIDO2 security keys, Windows Hello and passkeys. This log records those operations, such as credential creation (registration) and assertion (sign-in) requests, along with errors. Help desks use it to troubleshoot passkey and security-key sign-in problems.
>
> **SOC NOTE**: Shows when and by which relying party (website/app) passkey or security-key operations were requested, helping confirm or refute a user's sign-in claims and spot unexpected registrations of new authenticators (persistence via T1098.005 Device Registration / MFA method addition). Correlate with Entra sign-in logs and the HelloForBusiness and AAD Operational logs.

# purpose

Captures diagnostic events for WebAuthn/FIDO2 operations on the client. Learn lists `%SystemRoot%\System32\winevt\Logs\Microsoft-Windows-WebAuthN%40Operational.evtx` as one of the event logs collected by the Feedback Hub capture when troubleshooting Windows sign-in or on-premises resource access with FIDO2 security keys.
