---
created: 2026-11-29
fullpath: 'C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - crypto
  - certificates
aliases:
  - MachineKeys
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/windows-security/default-permissions-machinekeys-folders
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/internal-error-has-occurred-connecting-remote-machine
  - https://learn.microsoft.com/troubleshoot/windows-server/remote/rdp-error-general-troubleshooting
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/troubleshoot-extension-certificates-issues-windows-vm
  - https://learn.microsoft.com/troubleshoot/azure/virtual-machines/windows/serial-console-cmd-ps-commands
---

**fullpath**:C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys

# description

MachineKeys stores RSA private key containers for machine certificates (CryptoAPI). It is used by Certificate Services, IIS, Remote Desktop (the RDP self-signed certificate key) and Azure guest agent extensions. The related `Crypto\SystemKeys` folder holds other system keys.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the private keys that belong to certificates installed in the computer's certificate store. Each file is a key container with a long hex name. Services like IIS (HTTPS), Remote Desktop and ADFS use these keys. Wrong folder permissions break certificate creation and RDP.
>
> **SOC NOTE**: Private keys here can be stolen to impersonate servers, decrypt traffic, or forge tokens (e.g. ADFS token-signing; MITRE ATT&CK T1552.004 Private Keys, T1649 Steal or Forge Authentication Certificates). Tools like Mimikatz `crypto::certificates /export` or SharpDPAPI target these files with DPAPI machine keys. Watch for unusual processes reading this folder and for ACL changes.
>

# purpose

Stores certificate key pairs for the computer and for users. Default permissions are Administrators Full Control and Everyone special permissions (List Folder/Read Data, Read Attributes, Read Extended Attributes, Create Files/Write Data, Create Folders/Append Data, Write Attributes, Write Extended Attributes, Read Permissions) on this folder only, so admins can't read other users' private keys but can delete certificates. Bad permissions cause IIS "Failed to generate the certificate request", RDP "An internal error has occurred" (the RDP key starts with `f686aace6942fb7f7ceb231212eef4a4`), and Azure VM extension/backup failures.

# common files found

| file | description |
| --- | --- |
| `f686aace6942fb7f7ceb231212eef4a4_*` | Private key of the Remote Desktop self-signed certificate (Network Service Read, System Full Control). |
| `<hash>_<machine GUID>` | Private key container for a machine certificate, e.g. located with FindPrivateKey.exe by certificate thumbprint. |
