---
created: 2026-11-29
fullpath: 'C:\Windows\Fonts'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - fonts
aliases:
  - 'Fonts'
  - '%windir%\Fonts'
  - 'FontsFolder'
url:
  - https://learn.microsoft.com/windows/win32/gdi/font-installation-and-deletion
  - https://learn.microsoft.com/windows/security/operating-system-security/device-management/block-untrusted-fonts-in-enterprise
  - https://learn.microsoft.com/windows/win32/msi/fontsfolder
  - https://learn.microsoft.com/typography/fonts/windows_10_font_list
---

**fullpath**:C:\Windows\Fonts

# description

The system Fonts folder of Windows (`%windir%\Fonts`), where permanently installed fonts live. Windows Installer exposes it as the `FontsFolder` property, and installed fonts are registered under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts`. The Blocking untrusted fonts feature treats fonts in this folder as trusted.

## simple description

> ### 2026-11-29 Claude said
> This is where Windows keeps the fonts available to every user and application. Installing a font copies its file here and registers it in the registry. It contains TrueType (.ttf/.ttc), OpenType (.otf) and legacy raster (.fon) font files. Explorer shows it as a special shell view rather than a normal folder listing.
>
> **SOC NOTE**: Malicious or malformed fonts have been used for kernel/GDI exploits, which is why Windows offers Blocking untrusted fonts (fonts outside %windir%\Fonts are untrusted). Unusual non-font files (exe/dll) hidden here are suspicious since the shell view hides them; check file writes to this path and new values under the Fonts registry key.
>

# purpose

Learn: to install a font permanently, copy it into `%windir%\fonts` and either use the Fonts Control Panel or call `AddFontResource`/`AddFontResourceEx`; if only copied, it is available after a reboot. Permanent fonts are recorded under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts`. Blocking untrusted fonts recommends installing problematic fonts into `%windir%\Fonts` rather than excluding processes, because fonts there are trusted.

# common files found

Learn's Windows 10 font list names the font files shipped with Windows, for example `Iskpota.ttf`, `Estre.ttf`, `Latha.ttf`, `Vijaya.ttf` and `VerdanaPro-CondRegular.ttf` (supplemental fonts).
