---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\TokenBroker\Cache'
generator:
  - claude
  - microsoftlearn
tags:
  - directory
  - identity
  - credential-access
aliases:
  - Cache
  - TokenBroker
url:
  - https://learn.microsoft.com/fslogix/concepts-container-types
  - https://learn.microsoft.com/fslogix/troubleshooting-known-issues
  - https://learn.microsoft.com/windows-365/enterprise/windows-365-flex-user-experience-sync-overview
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\TokenBroker\Cache

# description

A folder under the per-user `AppData\Local\Microsoft\TokenBroker` directory used by the Windows token broker (Web Account Manager). Microsoft Learn documents the parent `TokenBroker` folder as nonroamable identity data in FSLogix profile containers and Windows 365 User Experience Sync, alongside `Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy`, `OneAuth` and `IdentityCache`.

## simple description

> ### 2026-11-29 Claude said
> This folder holds cached authentication data for the Windows Web Account Manager (WAM), the system component that signs apps such as Office, Teams and OneDrive in to Microsoft Entra ID and Microsoft accounts. The cached files are encrypted with DPAPI for the user. When the cache is missing or invalid, apps prompt the user to sign in again. It is tied to the device and user and is not meant to be copied between machines.
>
> **SOC NOTE**: Token caches are a target for token theft and replay (MITRE ATT&CK T1528 Steal Application Access Token, T1550.001 Application Access Token); with the user's DPAPI keys an attacker can decrypt cached tokens and access cloud resources. Look for non-Microsoft processes reading this folder, archiving of it, or exfiltration alongside `AppData\Roaming\Microsoft\Protect`.
>

# purpose

Microsoft Learn lists `AppData\Local\Microsoft\TokenBroker` as nonroamable identity data: FSLogix deletes it from the profile container at sign-out (roaming it via the `RoamIdentity` setting is not recommended), and Windows 365 User Experience Sync excludes it from user storage because it can't be used across devices. Starting in FSLogix 2210, content in this location is no longer roamed as part of the user profile; the `Cache` subfolder itself is not described separately.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
