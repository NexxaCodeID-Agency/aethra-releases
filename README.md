# Aethra Releases

Official download repository for **Aethra** by **NexxaCodeID** — a native Windows desktop AI workspace that connects your code editor or game engine to the AI tools you already use.

This repository hosts the **official Windows installers, checksums, and release notes** for each version of Aethra. It does not contain the application source code.

## Download

Get the latest version from the [Releases](https://github.com/NexxaCodeID-Agency/aethra-releases/releases/latest) page:

- **Platform:** Windows 10 / 11 (64-bit)
- **Direct download (always latest):** `https://github.com/NexxaCodeID-Agency/aethra-releases/releases/latest/download/Aethra-Setup.exe`
- **Website & Docs:** https://codeaethra.tech

Older versions and full changelogs are available under [Releases](https://github.com/NexxaCodeID-Agency/aethra-releases/releases).

## Verify your download

Every release includes a `SHA256SUMS.txt` file (and displays the SHA-256 hash in the release notes). After downloading, verify the installer before running it:

**PowerShell:**
```powershell
Get-FileHash .\Aethra-Setup.exe -Algorithm SHA256

```

**Command Prompt:**

```bat
certutil -hashfile "Aethra-Setup.exe" SHA256

```

Compare the output with `SHA256SUMS.txt`. If they do not match, **do not run the installer** and contact `support@codeaethra.tech`.

### Note on Windows SmartScreen

Aethra installers are currently **unsigned** while OV Code Signing is being prepared. Because of this, Windows SmartScreen or your browser may display an *"Unknown publisher"* warning. Once you have confirmed the SHA-256 checksum matches the official release, select **More info → Run anyway** to install.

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

```

```
