---
created: 2026-11-29
fullpath: 'C:\Windows\System32\net1.exe'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - executable
  - lolbin
aliases:
  - 'net1.exe'
  - 'net1'
  - 'net'
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/networking/net-commands-on-operating-systems
  - https://learn.microsoft.com/windows-server/administration/windows-commands/net-user
---

**fullpath**:C:\Windows\System32\net1.exe

# description

Companion binary of the Windows `net` command. Learn does not document net1.exe by name; it documents the NET command family (ACCOUNTS, USER, USE, LOCALGROUP and others) that the binary implements. Related: `net user`, `net use`.

## simple description

> ### 2026-11-29 Claude said
> net1.exe is a built-in Windows program that does the same job as net.exe: managing users, groups, shares, services and network drives from the command line. In practice net.exe often hands work off to net1.exe, so you will see both in process logs. It was originally kept for Y2K-era compatibility. Admins and scripts use it constantly, so context matters.
>
> **SOC NOTE**: Heavily used in discovery and lateral movement: `net1 user /domain`, `net1 group "domain admins" /domain`, `net1 localgroup administrators`, `net1 use` (ATT&CK T1087 Account Discovery, T1069 Permission Groups Discovery, T1136 Create Account, T1021.002 SMB). Calling net1.exe directly is a known evasion of rules that only watch net.exe; monitor 4688/Sysmon 1 for both.
>

# purpose

Learn (NET commands): perform operations on groups, users, account policies, shares and so on. Subcommands listed: ACCOUNTS, COMPUTER, CONFIG, CONTINUE, FILE, GROUP, HELP, HELPMSG, LOCALGROUP, NAME, PAUSE, PRINT, SEND, SESSION, SHARE, START, STATISTICS, STOP, TIME, USE, USER, VIEW.

# typical use cases

| usage | description |
| --- | --- |
| `net1 accounts` | Display local account lockout and password policy settings. |
| `net1 accounts /minpwlen:8` | Set the minimum password length on the local computer. |
| `net1 user` | List all user accounts on the local computer. |
| `net1 user tommyh` | Display information about the user account tommyh. |
| `net1 user jays Cyk4^g3B /add /passwordreq:yes /times:monday-friday,8am-5pm /fullname:"Jay Jamison"` | Add a user account with logon hours and full name. |

# options

| option | description |
| --- | --- |
| `ACCOUNTS` | Sets account and password policy settings on the local computer; can't be used on a domain controller. |
| `/FORCELOGOFF:{minutes \| NO}` | (ACCOUNTS) Minutes before a user is forced to log off when the account or logon hours expire; NO is default. |
| `/MINPWLEN:length` | (ACCOUNTS) Minimum password length, 0-14; default six. |
| `/MAXPWAGE:{days \| UNLIMITED}` | (ACCOUNTS) Maximum password age, 1-999; default 90. |
| `/MINPWAGE:days` | (ACCOUNTS) Minimum days before a password can be changed, 0-999; default 0. |
| `/UNIQUEPW:number` | (ACCOUNTS) Number of password changes before reuse; maximum 24. |
| `/DOMAIN` | (ACCOUNTS) Performs the operation on a domain controller of the current domain. |
| `USER <UserName> {<Password> \| *}` | Add, modify, delete or display user accounts; `*` prompts for the password. |
| `/domain` | (USER) Performs the operation on the domain controller of the primary domain. |
| `/add` | (USER) Adds a new user account. |
| `/delete` | (USER) Deletes the specified user account. |
| `/times:{... \| all}` | (USER) Days and times the user may sign in, in one-hour increments. |
| `/active:{yes \| no}` | (USER) Enables or disables the account; default yes. |
| `/comment:"<Text>"` | (USER) Account comment, up to 48 characters. |
| `/countrycode:<NNN>` | (USER) Country/Region code for help and error messages. |
| `/expires:{date \| never}` | (USER) Account expiration date. |
| `/fullname:"<Name>"` | (USER) User's full name. |
| `/homedir:<Path>` | (USER) Home directory path; must exist. |
| `/passwordchg:{yes \| no}` | (USER) Whether users can change their own password. |
| `/passwordreq:{yes \| no}` | (USER) Whether the account must have a password. |
| `/profilepath:[<Path>]` | (USER) Path for the user's sign-in profile. |
| `/scriptpath:<Path>` | (USER) Relative path to the user's sign-in script. |
| `/usercomment:"<Text>"` | (USER) Sets the User comment for the account. |
| `/workstations:{<ComputerName>[,...] \| *}` | (USER) Up to eight workstations the user may sign in from. |
| `COMPUTER`, `CONFIG`, `CONTINUE`, `FILE`, `GROUP`, `HELP`, `HELPMSG`, `LOCALGROUP`, `NAME`, `PAUSE`, `PRINT`, `SEND`, `SESSION`, `SHARE`, `START`, `STATISTICS`, `STOP`, `TIME`, `USE`, `VIEW` | _Not documented on Microsoft Learn at 2026/11/29 02:39 UTC_ |

