# Why Windows warns about VCIO AppPackager

- **SmartScreen** shows *"Windows protected your PC"* for a downloaded program it does not know yet. *More info > Run anyway* opens it.
- **Smart App Control** (Windows 11) accepts a program the Microsoft cloud service does not know only when it carries a valid digital signature. There is no exception per application.
- **Every version is a new file**, so an unsigned release starts unknown again.

Releases are not code-signed yet. Signing with a certificate in the name of Virtual Caffeine IO LLC is being set up. Until then, check each download against the `SHA256SUMS.txt` of its release:

```powershell
(Get-FileHash .\VCIO-AppPackager-<version>-win-x64.zip -Algorithm SHA256).Hash
```

The application checks this file by itself for its own updates, and once releases are signed it accepts an update only from the same publisher.
