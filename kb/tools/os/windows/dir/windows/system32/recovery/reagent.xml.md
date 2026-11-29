---
created: 2026-11-29
fullpath: 'C:\Windows\System32\Recovery\ReAgent.xml'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - file
  - recovery
aliases:
  - ReAgent.xml
url:
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/deploy-windows-re?view=windows-11
  - https://learn.microsoft.com/windows-hardware/manufacture/desktop/reagentc-command-line-options?view=windows-11
---

**fullpath**:C:\Windows\System32\Recovery\ReAgent.xml

# description

ReAgent.xml is the Windows Recovery Environment (Windows RE) configuration file managed by REAgentC.exe, the built-in tool that configures the Windows RE boot image and push-button reset recovery image. Learn's Windows RE deployment guidance uses it to verify that the BCD GUID entry for WinRE matches the WinRE GUID entry in reagent.xml. The default Winre.wim lives in the same \Windows\System32\Recovery folder.

## simple description

> ### 2026-11-29 Claude said
> ReAgent.xml is a small XML file that records how the Windows Recovery Environment is set up: whether it is enabled, where the WinRE image is, and its boot entry GUID. It is read and written by the reagentc command. If you run reagentc /info, much of what it shows comes from this file.
>
> **SOC NOTE**: Ransomware and wipers commonly run `reagentc /disable` to stop victims from using recovery (MITRE ATT&CK T1490 Inhibit System Recovery), which changes this file. Unexpected modification of ReAgent.xml, or WinRE status flipping to Disabled, is a strong signal alongside vssadmin/bcdedit tampering.

# purpose

- Holds the Windows RE configuration used by REAgentC. After deployment, run `reagentc /info` and verify that Windows RE status is enabled, its location is on the correct partition, and the BCD GUID entry for WinRE matches the WinRE GUID entry in reagent.xml.
- `reagentc /enable` runs automatically during the specialize pass; if no custom image is specified it enables Windows RE using the default Winre.wim from \Windows\System32\Recovery.
- On BIOS PCs a reagent.xml copy is on the system partition at \Recovery\<GUID>\; on UEFI PCs it is on the Windows RE Tools partition at \Recovery\WindowsRE\.
