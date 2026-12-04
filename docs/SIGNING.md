# Code signing (trust on Windows 11)

## Why Windows warns or blocks

- **SmartScreen** shows *"Windows protected your PC"* for a downloaded program it does not know yet. *More info > Run anyway* opens it.
- **Smart App Control** (Windows 11) asks Microsoft's cloud service about every program. When the service does not know the file, it accepts it only with a **valid digital signature** from a certificate authority of the Microsoft Trusted Root Program. There is no exception per application.
- **Every version is a new file**: an unsigned release starts unknown again. Only a signature changes this.

Until releases are signed, each download is checked against the `SHA256SUMS.txt` of its release (the application does this for its own updates). Build provenance attestations are not produced: the source repository is private, and GitHub only offers attestations for private repositories on GitHub Enterprise Cloud.

## Azure Artifact Signing

Releases are signed with the existing VirtualCaffeine Artifact Signing account. The values are in `signing-metadata.json` at the repository root:

| Setting | Value |
|---|---|
| Resource group | `rg-mdo-sensor` (West US 2) |
| Signing account | `mdo-agent-signing` |
| Certificate profile | `mdo-windows-release` (Public Trust) |
| Endpoint | `https://wus2.codesigning.azure.net/` |
| Timestamp | `http://timestamp.acs.microsoft.com` |

Certificates from `mdo-windows-release` carry `CN=Virtual Caffeine IO LLC, O=Virtual Caffeine IO LLC, L=Camano Island, S=Washington, C=US` (checked 2026-12-03), which is in `AppInfo.TrustedPublishers`. Releases are built with `-p:OfficialBuild=true` and then refuse any update that is not signed with exactly that subject, by a `Microsoft ID Verified CS` issuer, with the product name `VCIO AppPackager` (the profile also signs another product). The service issues a new three-day certificate daily; the RFC 3161 timestamp keeps signatures valid after it expires. If the identity validation ever changes name, add the new name to `TrustedPublishers` one release before signing with it, or copies already installed will refuse the update.

### In the build workflow (preferred)

The workflow signs `VCIOAppPackager.exe` and the two companion scripts embedded in it (`Publish-ToIntune.ps1`, `Sandbox-Test.ps1`). It signs in with GitHub's OIDC token through a federated credential, so no secret is stored in GitHub. It needs one Entra identity, which requires Aaron's approval before it is created:

1. An app registration, for example `vcio-apppackager-signing`, with no secret and no API permissions.
2. A federated credential on it for GitHub Actions. The VirtualCaffeineIO organisation issues OIDC subjects with immutable IDs: `repo:VirtualCaffeineIO@202211126/vcio-apppackager@1481454913:ref:refs/heads/main` (taken from the `azure/login` log). A credential with the plain-name subject does not match. Tag builds would need one credential per tag, so release from `main`.
3. **Artifact Signing Certificate Profile Signer** for its service principal, scoped to `mdo-windows-release`.
4. Repository variables `AZURE_CLIENT_ID` and `AZURE_TENANT_ID`. The account, profile and endpoint default to the values above; `SIGNING_ENDPOINT`, `SIGNING_ACCOUNT` and `SIGNING_PROFILE` override them.

With `AZURE_CLIENT_ID` empty the build is unsigned. Once it is set, a signing that does not produce a valid, timestamped signature stops the release (`tools/Assert-Signature.ps1`).

```bash
APP_ID=$(az ad app create --display-name vcio-apppackager-signing --query appId -o tsv)
az ad sp create --id "$APP_ID"
az ad app federated-credential create --id "$APP_ID" --parameters '{
  "name": "github-main-ids",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:VirtualCaffeineIO@202211126/vcio-apppackager@1481454913:ref:refs/heads/main",
  "audiences": ["api://AzureADTokenExchange"]
}'
PROFILE=$(az resource show -g rg-mdo-sensor --namespace Microsoft.CodeSigning \
  --parent codeSigningAccounts/mdo-agent-signing --resource-type certificateProfiles \
  -n mdo-windows-release --query id -o tsv)
az role assignment create --assignee "$APP_ID" --role "Artifact Signing Certificate Profile Signer" --scope "$PROFILE"
```

### On a Windows machine (no new identity)

Needs the Windows SDK's x64 `signtool.exe`, Microsoft's matching x64 `Azure.CodeSigning.Dlib.dll` with the Artifact Signing client dependencies, the GitHub CLI, and `az login` as the existing account that holds the Signer role on `mdo-windows-release`. After the workflow has published `vX.Y.Z` unsigned:

```powershell
.\tools\Sign-Release.ps1 -Version X.Y.Z -ArtifactSigning -Dlib <path>\x64\Azure.CodeSigning.Dlib.dll -Upload
```

The script downloads the release from `VirtualCaffeineIO/vcio-apppackager-releases`, checks it against `SHA256SUMS.txt`, signs the executable (`signtool sign /fd SHA256 /tr http://timestamp.acs.microsoft.com /td SHA256 /dlib ... /dmdf signing-metadata.json`), verifies it (`signtool verify /pa /v /tw`), rebuilds the zip and `SHA256SUMS.txt`, and replaces them in the release. This path signs the executable only; the scripts embedded in it stay unsigned. Keep credentials out of the repository and out of chat.

### Check

Publish a new version (raise `<Version>` in `src/AppPackager/AppPackager.csproj` and push to `main`). The release notes in `VirtualCaffeineIO/vcio-apppackager-releases` name the signer. On a Windows machine: `Get-AuthenticodeSignature .\VCIOAppPackager.exe` shows `Valid` and `CN=Virtual Caffeine IO LLC`.
