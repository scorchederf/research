---
created: 2026-11-29
fullpath: 'C:\Windows\SYSVOL\domain\Policies'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - active-directory
  - group-policy
aliases:
  - "Policies"
  - "SYSVOL Policies"
  - "Group Policy Template (GPT) store"
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/group-policy/reset-user-rights-in-default-domain-group-policy
  - https://learn.microsoft.com/troubleshoot/windows-server/group-policy/manage-group-policy-adm-file
  - https://learn.microsoft.com/troubleshoot/windows-server/group-policy/rebuild-sysvol-tree-and-content-in-a-domain
  - https://learn.microsoft.com/windows/win32/vss/backing-up-and-restoring-an-frs-replicated-sysvol-folder
  - https://learn.microsoft.com/fslogix/how-to-use-group-policy-templates
---

**fullpath**:C:\Windows\SYSVOL\domain\Policies

# description

Folder on each Active Directory domain controller that holds the Group Policy Templates (GPTs), one folder per domain GPO named by its GUID. It is part of the SYSVOL share (default path `%SystemRoot%\Sysvol`), replicated between domain controllers by DFSR or FRS, while the matching Group Policy container is replicated through Active Directory. It also hosts the `PolicyDefinitions` central store for ADMX/ADML files.

## simple description

> ### 2026-11-29 Claude said
> This is where a domain controller stores the file part of every Group Policy Object. Each GPO has a folder named after its GUID containing machine and user settings, security templates, scripts and other files. Every domain computer reads this location over the network (\\domain\SYSVOL\domain\Policies) to apply Group Policy. It is copied to all domain controllers automatically.
>
> **SOC NOTE**: Any authenticated user can read it, so attackers enumerate it for credentials (Groups.xml cpassword, T1552.006 Group Policy Preferences) and logon scripts. Write access lets an attacker push malware or scheduled tasks domain-wide (T1484.001 Group Policy Modification). Watch for new or changed GPT files, Gpt.ini version bumps, Event ID 5136/5137 on groupPolicyContainer objects and 5145 share access on DCs.
>

# purpose

Stores the Group Policy Template for each domain GPO. Learn notes that each domain GPO maintains a single folder (the GPT) in SYSVOL, that only the GPT is replicated by SYSVOL replication, and that both the GPT and the Active Directory Group Policy container must be available on a domain controller for Group Policy to work. The default domain GPOs required for authentication are Default Domain Policy `{31B2F340-016D-11D2-945F-00C04FB984F9}` and Default Domain Controllers Policy `{6AC1786C-016F-11D2-945F-00C04fB984F9}`.

# common files found

| file / folder | description |
| --- | --- |
| `{GUID}` | One Group Policy Template folder per domain GPO. |
| `{GUID}\Gpt.ini` | Controls the GPO template version number. |
| `{GUID}\Machine\Microsoft\Windows NT\SecEdit\Gpttmpl.inf` | Security template, including user-rights assignments. |
| `{GUID}\Adm\*.adm` | ADM files stored in the GPT when the GPO was last edited with legacy templates. |
| `PolicyDefinitions` | Central store for language-neutral ADMX files. |
| `PolicyDefinitions\<culture>` | Language-specific ADML files (for example `en-us`). |
