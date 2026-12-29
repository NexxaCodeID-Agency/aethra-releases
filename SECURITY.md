# Security Policy

## Reporting a vulnerability

Please do not report security issues in public GitHub issues.

Send your report by email to **security@codeaethra.tech**. Include:

- A description of the issue and its impact
- Steps to reproduce it
- The Aethra version and Windows version you tested

We will acknowledge your report, investigate, and keep you updated on the fix. We ask that you give us reasonable time to address the issue before any public disclosure.

## Supported versions

Security fixes are provided for the latest released version of Aethra. Please update to the newest release from the [Releases](https://github.com/NexxaCodeID-Agency/aethra-releases/releases) page.

## Verifying releases

Each release includes a `SHA256SUMS.txt` file. Verify your download before running it:

```bat
certutil -hashfile "Aethra-Setup.exe" SHA256
```
