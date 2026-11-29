---
created: 2026-11-29
fullpath: 'C:\Users\<user>\AppData\Local\Microsoft\Windows\Explorer\thumbcache_*.db'
generator:
  - claude
  - microsoftlearn
tags:
  - windows/file
  - forensics/thumbnails
aliases:
  - thumbcache_*.db
  - Thumbnail cache
url:
  - https://learn.microsoft.com/windows/win32/api/thumbcache/nn-thumbcache-ithumbnailcache
  - https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-windowsexplorer
  - https://learn.microsoft.com/answers/a/12880989
---

**fullpath**:C:\Users\<user>\AppData\Local\Microsoft\Windows\Explorer\thumbcache_*.db

# description

The `thumbcache_*.db` files in the user's Explorer folder are the global Windows thumbnail cache introduced in Windows Vista, replacing the per-folder `Thumbs.db` of Windows XP. Applications access it through the Thumbnail Cache API (`IThumbnailCache`), and caching can be turned off by the `NoCacheThumbNailPictures` policy.

## simple description

> ### 2026-11-29 Claude said
> These files store small preview images (thumbnails) of pictures, videos and documents that the user viewed in File Explorer. The files are split by thumbnail size (e.g. thumbcache_32.db, _96, _256, _1024) plus an index file. Thumbnails can remain in the cache after the original files are deleted.
>
> **SOC NOTE**: Can prove a user viewed images or documents that no longer exist (including from USB drives or network shares), useful in insider, data theft and illicit content cases. Parse with thumbcache viewers and match cache IDs against Windows Search data. Clearing the cache is a potential anti-forensics indicator (T1070.004).
>

# purpose

Windows Vista and later use a global thumbnail cache, shared across applications, instead of a per-folder Thumbs.db file, which supports previews and queries across folders. If a thumbnail is not cached, it is extracted from the source file using registered `IExtractImage` or `IThumbnailProvider` implementations and placed in the cache. Learn notes that on shared or security-sensitive computers the thumbnail cache can be read by everyone, so the cache can be turned off by policy.


