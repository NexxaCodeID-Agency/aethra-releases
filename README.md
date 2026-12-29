Markdown
# Aethra Releases

Official Windows x64 installer releases and checksums for **Aethra Desktop AI Workspace** by **NexxaCodeID**.

- **Website & Docs:** https://codeaethra.tech
- **Download Latest:** https://github.com/NexxaCodeID-Agency/aethra-releases/releases/latest/download/Aethra-Setup.exe
- **Support / Security:** `support@codeaethra.tech` · `security@codeaethra.tech`

## Verify Your Download (SHA-256)

Compare the checksum of `Aethra-Setup.exe` against the `SHA256SUMS.txt` attached to each release:

**PowerShell:**
```powershell
Get-FileHash .\Aethra-Setup.exe -Algorithm SHA256
```
Command Prompt (cmd):
```
certutil -hashfile Aethra-Setup.exe SHA256
```

Compare the output with `SHA256SUMS.txt`. If they do not match, **do not run the installer** and contact `support@codeaethra.tech`.

## Windows SmartScreen Notice
Aethra installers are currently unsigned during early release, so Windows SmartScreen may display an Unknown publisher prompt. Always verify that your download comes from codeaethra.tech or this repository and matches the published SHA-256 hash before clicking More info → Run anyway.

## Security highlights

* **Local secret protection:** API keys stored locally are encrypted with **Windows DPAPI**.
* **Handoff redaction:** Cross-AI handoff (`!handoff` → `!continue`) automatically redacts detected secrets before sharing context.
* **No source-code storage:** Your project files stay on your machine and are only accessed by the AI tabs you explicitly connect.

## Legal

* Terms of Service: https://codeaethra.tech/terms
* Privacy Policy: https://codeaethra.tech/privacy
* Security Architecture: https://codeaethra.tech/security

Copyright © NexxaCodeID. All rights reserved. The software is provided under the Aethra Terms of Service. Reverse engineering, decompiling, and redistribution are not permitted except where allowed by law.

## Support and security reports

* Support: `support@codeaethra.tech`
* Security vulnerabilities: see [SECURITY.md](SECURITY.md) or email `security@codeaethra.tech`
