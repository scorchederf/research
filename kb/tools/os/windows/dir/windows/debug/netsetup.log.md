---
created: 2026-11-29
fullpath: 'C:\Windows\debug\NetSetup.LOG'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - logs/domain-join
aliases:
  - NetSetup.LOG
  - Netsetup.log
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/domain-join-networking-errors
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/domain-join-log-analysis
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/active-directory-domain-join-troubleshooting-guidance
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/error-0x569-not-granted-logon-type
  - https://learn.microsoft.com/windows-server/identity/ad-ds/manage/active-directory-domain-join-permissions
---

**fullpath**:C:\Windows\debug\NetSetup.LOG

# description

`NetSetup.log` is the Windows log file that records Active Directory domain join activities on the client, located at `%windir%\debug\NetSetup.log`. It is enabled by default and is used with network traces to troubleshoot domain join failures; Microsoft's Auth Scripts and TSS tool collect it automatically.

## simple description

> ### 2026-11-29 Claude said
> NetSetup.LOG is a plain-text log that Windows writes whenever a computer joins, leaves or renames in an Active Directory domain. It shows which domain controller was contacted, which account was used and the status code of each step (for example NetpDoDomainJoin: status: 0x0). It is always on, so it is a reliable record of domain membership changes.
>
> **SOC NOTE**: Useful to confirm when and by whom a host was joined/unjoined (e.g. rogue or attacker-controlled domain joins, machine account abuse related to T1098/T1136.002) and to identify the DC contacted. Correlate with Security 4741/4742 on DCs and System events on the client.
>

# purpose

Contains most information about domain join activities on the client machine. It records the DC selected for the join (e.g. `NetpDsGetDcName: found DC`), connection status, and the final `NetpDoDomainJoin` status code. Comparing the log from a failed join with a successful one helps identify the cause, such as `NERR_AccountReuseBlockedByPolicy` or `0x569` logon type errors.


