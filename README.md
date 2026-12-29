# Aethra Releases

Official download page for **Aethra**, a Windows desktop AI workspace that connects your game engine or code editor to the AI tools you already use.

This repository hosts the **signed installers and release notes** for each version of Aethra. It does not contain the application source code.

## Download

Download the latest version from the [Releases](https://github.com/NexxaCodeID-Agency/aethra-releases/releases/latest) page.

- **Windows 10 / 11 (64-bit)**
- Latest direct download: `https://github.com/NexxaCodeID-Agency/aethra-releases/releases/latest/download/<installer-name>.exe`

Older versions are listed under [Releases](https://github.com/NexxaCodeID-Agency/aethra-releases/releases), each with its own release notes.

## Verify your download

Every release includes a `SHA256SUMS.txt` file. After downloading, check the installer's hash:

```bat
certutil -hashfile "Aethra-Setup.exe" SHA256
```

Compare the output with the value in `SHA256SUMS.txt`. If they do not match, do not run the installer, and contact us.

## Legal

- Terms of Service: https://codeaethra.tech/terms
- Privacy Policy: https://codeaethra.tech/privacy
- Security Architecture: https://codeaethra.tech/security

Copyright © NexxaCodeID. All rights reserved. The software is provided under the terms of the Aethra Terms of Service. Reverse engineering, decompiling, and redistribution are not permitted except where allowed by law.

## Support and security

- Support: support@codeaethra.tech
- Security reports: see [SECURITY.md](SECURITY.md)
