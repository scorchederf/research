---
created: 2026-11-29
fullpath: 'C:\Windows\System32\winevt\Logs\Microsoft-Windows-Authentication%4AuthenticationPolicyFailures-DomainController.evtx'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - event-log
  - active-directory
  - kerberos
  - authentication-policy
aliases:
  - Microsoft-Windows-Authentication%4AuthenticationPolicyFailures-DomainController.evtx
  - Authentication Policy Failures - Domain Controller
  - AuthenticationPolicyFailures-DomainController
url:
  - https://learn.microsoft.com/windows-server/identity/ad-ds/manage/how-to-configure-protected-accounts
  - https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/authentication-policies-and-authentication-policy-silos
---

**fullpath**:C:\Windows\System32\winevt\Logs\Microsoft-Windows-Authentication%4AuthenticationPolicyFailures-DomainController.evtx

# description

Event log file for the **Authentication Policy Failures - Domain Controller** administrative log (Applications and Services Logs > Microsoft > Windows > Authentication) on domain controllers. Introduced with Windows Server 2012 R2 Authentication Policies and Authentication Policy Silos, alongside the Protected User - Client and Protected User Failures - Domain Controller logs.

## simple description

> ### 2026-11-29 Claude said
> This log lives on domain controllers and records when an AD authentication policy or policy silo blocks (or, in audit mode, would block) a logon. Authentication policies restrict where privileged accounts can sign in from and limit their Kerberos ticket lifetime. The log is off by default and must be enabled. It shows the account, device, policy and silo involved.
>
> **SOC NOTE**: Valuable for tiered-admin environments: events 101/105/106 show blocked NTLM or Kerberos attempts by protected accounts from disallowed hosts, which can reveal lateral movement or stolen admin credentials being used from the wrong tier (MITRE T1078.002 Domain Accounts, T1550 Use Alternate Authentication Material). Audit-mode events 305/306 help validate policies before enforcement. Enable it and forward it from all DCs.
>

# purpose

Makes it easier to discover failures due to Authentication Policies. The log is disabled by default; enable it by right-clicking the log name and selecting **Enable Log**. Events are similar in content to the Kerberos TGT and service ticket auditing events.

# events

| event ID | description |
| --- | --- |
| 101 | NTLM sign-in failure because an authentication policy is configured; access control restrictions can't be applied to NTLM. Shows account, device, policy and silo names. |
| 105 | Kerberos TGT denied because the device didn't meet the enforced access control restrictions. Shows account, device, policy, silo and TGT lifetime. |
| 305 | Audit mode: a Kerberos TGT would be denied because the device didn't meet the restrictions. |
| 106 | Kerberos service ticket denied because the user, device, or both don't meet the enforced restrictions. Shows device, policy and silo names. |
| 306 | Audit mode: a Kerberos service ticket would be denied because the user, device, or both don't meet the restrictions. |
