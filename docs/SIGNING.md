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

### In the build workflow

`build.yml` has three jobs. **build** runs the tests and captures with no secret and no OIDC token, for pull requests and pushes to `main`. **sign** (a push to `main`, or *Run workflow* on `main`) signs the two companion scripts embedded in the executable (`Publish-ToIntune.ps1`, `Sandbox-Test.ps1`), builds the release with them, then signs `VCIOAppPackager.exe`. **release** checks the signature again and publishes the zip and `SHA256SUMS.txt` with `RELEASES_TOKEN`. `sign` and `release` run in the GitHub environment `release`, whose deployments are limited to `main`; `RELEASES_TOKEN` is a secret of that environment only. Actions are pinned to commits and the `TrustedSigning` module to a version. A release is always signed: missing settings, a failed signing, or a signature that is not valid and timestamped stops it (`tools/Assert-Signature.ps1`). A published release is never signed afterwards.

The signing job signs in with GitHub's OIDC token through a federated credential, so no Azure secret is stored in GitHub:

1. The app registration `vcio-apppackager-signing`, with no secret and no API permissions.
2. A federated credential for the environment. The VirtualCaffeineIO organisation issues OIDC subjects with immutable IDs, and a job in an environment gets the environment subject: `repo:VirtualCaffeineIO@202211126/vcio-apppackager@1481454913:environment:release` (credential `github-release-env`, added 2026-12-04). A credential with the plain-name subject does not match. The older `ref:refs/heads/main` credentials are no longer used by the workflows and can be deleted once 1.4.2 is released.
3. **Artifact Signing Certificate Profile Signer** for its service principal, scoped to `mdo-windows-release`.
4. Repository variables `AZURE_CLIENT_ID` and `AZURE_TENANT_ID`. The account, profile and endpoint default to the values above; `SIGNING_ENDPOINT`, `SIGNING_ACCOUNT` and `SIGNING_PROFILE` override them.

```bash
az ad app federated-credential create --id "$APP_ID" --parameters '{
  "name": "github-release-env",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:VirtualCaffeineIO@202211126/vcio-apppackager@1481454913:environment:release",
  "audiences": ["api://AzureADTokenExchange"]
}'
PROFILE=$(az resource show -g rg-mdo-sensor --namespace Microsoft.CodeSigning \
  --parent codeSigningAccounts/mdo-agent-signing --resource-type certificateProfiles \
  -n mdo-windows-release --query id -o tsv)
az role assignment create --assignee "$APP_ID" --role "Artifact Signing Certificate Profile Signer" --scope "$PROFILE"
```

## The application database signature

`catalog.json.gz` gives the installer links, their SHA-256, the switches and the detection of every package built from it, so the application reads only a database signed by VirtualCaffeine.

| Setting | Value |
|---|---|
| Key Vault | `kv-vcio-apppkg` (resource group `rg-mdo-sensor`, West US 2, RBAC, purge protection) |
| Key | `catalog-signing`, EC P-256, not exportable, operations sign and verify |
| Signing identity | `vcio-apppackager-signing`: *Key Vault Crypto User* on that key only |
| Algorithm | ES256 over `SHA-256("VCIO AppPackager application database v1\n" + <lowercase hex SHA-256 of catalog.json.gz> + "\n")` |
| Signature file | `catalog.json.gz.sig` beside the database (JSON: format, alg, sha256, signature, kid) |

The `build` job of `catalog.yml` parses winget-pkgs without any secret. The `publish` job (environment `release`) asks Key Vault to sign the digest printed by `VCIO.CatalogBuilder --signing-digest`, writes the signature file with `--write-signature`, which fails unless the public key pinned in `src/AppPackager.Engine/Core/CatalogSignature.cs` accepts it, and only then uploads. The variable `CATALOG_SIGNING_KEY` overrides the key address. A release of the application waits until `catalog.json.gz.sig` is published.

To change the key: create the new key, add its public key (SubjectPublicKeyInfo, base64) to `CatalogSignature.PinnedKeys` and release, then point `CATALOG_SIGNING_KEY` at the new key, and remove the old public key a release later. A mirror (Settings > Components > Update address) must serve `catalog.json.gz.sig` beside the database.

### Check

Publish a new version (raise `<Version>` in `src/AppPackager/AppPackager.csproj` and push to `main`). The release notes in `VirtualCaffeineIO/vcio-apppackager-releases` name the signer. On a Windows machine: `Get-AuthenticodeSignature .\VCIOAppPackager.exe` shows `Valid` and `CN=Virtual Caffeine IO LLC`.
