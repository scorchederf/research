---
created: 2026-11-29
fullpath: 'C:\Program Files\Microsoft\Exchange Server\V15\FrontEnd\HttpProxy\owa\auth'
generator:
  - claude
  - microsoftlearn
tags:
  - windows
  - directory
  - exchange
  - owa
aliases:
  - auth
  - OWA auth folder
url:
  - https://learn.microsoft.com/troubleshoot/exchange/client-connectivity/exchange-security-update-issues
  - https://learn.microsoft.com/exchange/clients/outlook-on-the-web/customize-outlook-on-the-web
  - https://learn.microsoft.com/exchange/architecture/client-access/disable-exchange-admin-center-access
---

**fullpath**:C:\Program Files\Microsoft\Exchange Server\V15\FrontEnd\HttpProxy\owa\auth

# description

The `owa\auth` folder sits under the Client Access (front end) HTTP proxy part of an Exchange Server 2013/2016/2019/SE install (`%ExchangeInstallPath%FrontEnd\HttpProxy\owa\auth`). It holds the version-specific files for the Outlook on the web sign-in, language selection and error pages. Related folders are `FrontEnd\HttpProxy\ecp` and `ClientAccess\Owa`.

## simple description

> ### 2026-11-29 Claude said
> This folder holds the web pages and images that users see when they sign in to Outlook on the web (OWA) on an Exchange server. It is served by IIS on the internet-facing Client Access front end. Each Exchange build adds a subfolder named after its version number. Admins rarely touch it except to brand the sign-in page.
>
> **SOC NOTE**: This is one of the folders attackers most often drop web shells into on Exchange servers (ProxyLogon/ProxyShell, e.g. `.aspx` files in `owa\auth`; MITRE ATT&CK T1505.003 Web Shell, T1190 Exploit Public-Facing Application). Changed sign-in pages can also harvest credentials. Look for unexpected `.aspx`/`.ashx` files, recently changed files, and IIS logs or `Logging\HttpProxy` logs showing requests to unusual file names here.
>

# purpose

Contains the Outlook on the web sign-in, language selection and error page resources, under `<ExchangeVersion>` subfolders (for example `15.1.2106`). Images such as `favicon.ico`, `Sign_in_arrow.png` and `olk_logo_white_cropped.png` live in `owa\auth\<ExchangeVersion>\themes\resources` and can be replaced to customize the pages. Security update installs fail with error 1603 if the installer can't access the version folder here; expected permissions are Read for Authenticated Users and Full Control for SYSTEM and local Administrators, with inheritance enabled.

# common files found

| file | description |
| --- | --- |
| `<ExchangeVersion>\` | Version-named subfolder created for each Exchange build (for example `15.1.2106`). |
| `<ExchangeVersion>\themes\resources\favicon.ico` | Sign-in page favicon (16 x 16). |
| `<ExchangeVersion>\themes\resources\Sign_in_arrow.png` | Sign-in arrow image (`Sign_in_arrow_rtl.png` for right-to-left languages). |
| `<ExchangeVersion>\themes\resources\olk_logo_white_cropped.png` | Outlook logo on the sign-in page (265 x 310). |
