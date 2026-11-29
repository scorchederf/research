---
created: 2026-11-29
fullpath: 'C:\Windows\SYSVOL\sysvol'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - active-directory
  - group-policy
  - domain-controller
aliases:
  - sysvol
  - SYSVOL share
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/active-directory/relocate-sysvol-tree-frs-for-replication
  - https://learn.microsoft.com/troubleshoot/windows-server/group-policy/rebuild-sysvol-tree-and-content-in-a-domain
  - https://learn.microsoft.com/troubleshoot/windows-server/group-policy/missing-sysvol-and-netlogon-shares
---

**fullpath**:C:\Windows\SYSVOL\sysvol

# description

`%SystemRoot%\SYSVOL\SYSVOL` is the folder on a domain controller that is shared as **SYSVOL** and contains a junction named after the DNS domain that links to `%SystemRoot%\SYSVOL\domain`. The SYSVOL tree is replicated between domain controllers by FRS or DFS Replication. Related shares and tools: NETLOGON, `ntfrsutl`, `linkd`, `repadmin`.

## simple description

> ### 2026-11-29 Claude said
> SYSVOL is a shared folder that exists on every Active Directory domain controller. It holds Group Policy files and logon scripts that all domain computers download. Every domain user can read it, and its content is copied automatically between domain controllers. If it is missing or broken, Group Policy and logons fail across the domain.
>
> **SOC NOTE**: Attackers read SYSVOL for credentials: Group Policy Preferences XML files can contain cpassword values (MITRE ATT&CK T1552.006), and scripts may contain hard-coded secrets. Write access lets attackers push malicious GPOs or logon scripts domain-wide (T1484.001, T1037.003). Monitor file changes under Policies and scripts, and Event 5145 (detailed file share) for access to SYSVOL.
>

# purpose

The SYSVOL is a collection of folders, file system reparse points, and Group Policy settings replicated by FRS (or DFSR). Replication distributes a consistent copy of Group Policy settings and scripts among domain controllers; member computers and domain controllers access the tree through the Sysvol and Netlogon shares. The `SYSVOL\SYSVOL\<DNS domain name>` junction points to `%SystemRoot%\SYSVOL\domain`.

# common files found

| path | description |
| --- | --- |
| `<DNS domain name>` | Junction to `%SystemRoot%\SYSVOL\domain`, the replica set root. |
| `<DNS domain name>\Policies\{GUID}` | One folder per Group Policy object, each with `Adm`, `MACHINE` and `USER` subfolders. |
| `<DNS domain name>\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}` | Default Domain Policy. |
| `<DNS domain name>\Policies\{6AC1786C-016F-11D2-945F-00C04fB984F9}` | Default Domain Controllers Policy. |
| `<DNS domain name>\scripts` | Logon scripts, shared as NETLOGON. |
| `<DNS domain name>\DO_NOT_REMOVE_NtFrs_PreInstall_Directory` | FRS pre-install directory. |
