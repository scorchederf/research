---
created: 2026-11-29
fullpath: 'C:\Users\<user>\.aws\credentials'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - aws
  - credentials
aliases:
  - "credentials"
  - "AWS shared credentials file"
url:
  - https://learn.microsoft.com/power-automate/desktop-flows/actions-reference/aws
---

**fullpath**:C:\Users\<user>\.aws\credentials

# description

_Not documented on Microsoft Learn at 2026/11/29 02:35 UTC_

## simple description

> ### 2026-11-29 Claude said
> This is the AWS shared credentials file used by the AWS CLI, AWS SDKs and AWS Tools for PowerShell. It is a plain-text INI file with named profiles, each holding an `aws_access_key_id`, `aws_secret_access_key` and optionally a session token. Tools read the `[default]` profile unless another profile is chosen.
>
> **SOC NOTE**: High-value credential target (MITRE ATT&CK T1552.001 Credentials In Files): infostealers and attackers grab this file to pivot into the AWS account. Watch for unexpected processes reading it, check the keys' CloudTrail activity after compromise, and rotate any key found on a compromised host.
>

# purpose

Learn's Power Automate AWS actions page documents that the **Create EC2 session** action can authenticate with a credentials file instead of access keys, using a **Profile name** (default `default`) and a **Profile location** that points to the credentials file containing the profile. Learn does not document the default `%USERPROFILE%\.aws\credentials` location or file format.

