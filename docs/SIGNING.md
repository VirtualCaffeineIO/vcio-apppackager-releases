# Signing, and why Windows may still warn

Releases since 1.0.0 are code-signed by **Virtual Caffeine IO LLC** with Azure Artifact Signing. The executable and the PowerShell scripts embedded in it carry the signature, and every release also lists SHA256 checksums.

To check a download yourself:

```powershell
# The signer should be CN=Virtual Caffeine IO LLC and the status Valid
Get-AuthenticodeSignature .\VCIO.AppPackager.exe | Format-List Status, SignerCertificate

# The zip should match the line for it in SHA256SUMS.txt from the same release
(Get-FileHash .\VCIO-AppPackager-<version>-win-x64.zip -Algorithm SHA256).Hash
```

Why a signed file can still get a warning:

- **SmartScreen** builds reputation over time. A publisher it has seen little of may still get *Windows protected your PC* for a while. *More info > Run anyway* opens it.
- **Smart App Control** on Windows 11 allows a program it hasn't seen before only when it carries a valid signature, which releases do. It has no per-app exceptions.
- **App Control for Business** policies decide by publisher, file hash or path. An administrator can allow the publisher `Virtual Caffeine IO LLC`.

AppPackager verifies its own updates: the download must match `SHA256SUMS.txt` and be signed by the same publisher as the copy that's running.
