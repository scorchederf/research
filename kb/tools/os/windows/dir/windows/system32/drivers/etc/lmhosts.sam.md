---
created: 2026-11-29
fullpath: 'C:\Windows\System32\drivers\etc\lmhosts.sam'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - networking
  - netbios
aliases:
  - "lmhosts.sam"
  - "Lmhosts.sam"
  - "LMHOSTS sample file"
url:
  - https://learn.microsoft.com/troubleshoot/windows-server/windows-security/trust-between-windows-ad-domain-not-work-correctly
  - https://learn.microsoft.com/troubleshoot/windows-client/networking/tcpip-and-nbt-configuration-parameters
---

**fullpath**:C:\Windows\System32\drivers\etc\lmhosts.sam

# description

Sample LMHOSTS file shipped in `%SystemRoot%\System32\Drivers\Etc`, documenting the format of the LMHOSTS file used for NetBIOS name resolution. The active file is `LMHOSTS` (no extension) in the same folder; NBT searches it for names not resolved by WINS or broadcast when `EnableLmhosts` is 1. Related tools are `nbtstat` and the HOSTS file.

## simple description

> ### 2026-11-29 Claude said
> This is a sample/template text file that explains how to write an LMHOSTS file, which maps NetBIOS computer names to IP addresses. Windows itself does not use the `.sam` file; it only reads a file named `lmhosts` with no extension. Admins copy the sample, rename it and add entries such as domain controllers with `#PRE` and `#DOM` tags. It is a legacy feature from the NetBIOS/WINS era.
>
> **SOC NOTE**: The sample should be unchanged; a live `lmhosts` file with unexpected entries can redirect NetBIOS name resolution to an attacker host (similar to hosts-file tampering, T1565.001 / adversary-in-the-middle T1557). `#INCLUDE` lines pointing to UNC paths are especially suspicious. Check `nbtstat -c` for preloaded cache entries.
>

# purpose

Reference sample for the LMHOSTS format. Learn advises viewing the Lmhosts.sam sample file for information about the LMHOSTS file, then saving the real LMHOSTS file to `%SystemRoot%\System32\Drivers\Etc`, loading it into the cache with `NBTSTAT -R`, and checking it with `NBTSTAT -c`. Entries use tags such as `#PRE` and `#DOM:<domain>`, and the quoted domain name with `\0x1b` must total 20 characters.
