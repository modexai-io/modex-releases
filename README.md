# Modex Releases

Official downloads for **Modex Desktop**. This repository contains no source code — only
published release artifacts and their release notes.

**Download page: <https://modexai.io/downloads.html>**

That page always points at the current release and shows the SHA-256 you should expect. Start
there rather than browsing tags here.

## Releases are unsigned during the public preview

Modex Desktop 0.1.x ships **without a code-signing certificate**. Windows SmartScreen will warn
you, and some antivirus products may quarantine the installer. This is expected, and it is why we
publish a checksum for every release.

**We will never ask you to disable Windows Defender or any other security software.** If you see
that instruction anywhere claiming to come from us, it did not.

## Verify your download

After downloading, check the file against the SHA-256 published on the release page:

```powershell
certutil -hashfile Modex-Desktop-0.1.0-x64.exe SHA256
```

If the value does not match, delete the file and do not run it — then tell us
(see [SECURITY.md](SECURITY.md)).

## Release tags

Desktop releases are tagged `desktop-v<version>` (for example `desktop-v0.1.0`).

Published releases are **immutable**: once a release exists, its tag and assets cannot be replaced.
A problem in a shipped build is fixed by publishing a new patch version, never by swapping the file
you already verified.

## Questions

General: <hello@modexai.io> · Privacy and security: <support@modexai.io>
