# Security

## Reporting a problem

Report security issues privately, never in a public issue. Use *Security > Report a vulnerability* on this repository if GitHub offers it, or reach VirtualCaffeine through [virtualcaffeine.io](https://virtualcaffeine.io). Fixes ship as a new release, and reporters are credited unless they'd rather not be.

Only the latest release is supported. **Settings > General > Check now** updates a copy in place.

## Where the risk is

Packages built with AppPackager run as SYSTEM on every device they're assigned to. Treat them like any other code you deploy:

- Actions and PowerShell snippets you add go into the package exactly as written. Review them.
- The application database is built from winget-pkgs, a community repository. Silent switches and download URLs in it are starting points, not guarantees.
- Prefer installers the database recognizes by hash, test in Windows Sandbox, and assign to a pilot group first.

## What AppPackager checks for you

**Installers from the catalog** come from the vendor URL in the winget manifest and must match the manifest's SHA256. A file that doesn't match is thrown away.

**PSAppDeployToolkit** comes from the project's official GitHub releases. Its module and launcher must carry a valid Authenticode signature from the toolkit's publisher or the template is refused, and those signatures are checked again before every build, so a modified module or launcher never ends up in a package. A copy that fails the check is reinstalled from the official release. A new template is also checked for structure before it replaces the working one. The template's unsigned files (configuration, strings, the extensions module) can't be signature-checked, so keep the data folder writable only by your own account.

**IntuneWinAppUtil.exe** comes from Microsoft's repository and is used only with a valid Microsoft signature. Otherwise it's deleted and the built-in packager is used.

**Generated scripts** write every value you type as a single-quoted PowerShell literal, and Windows PowerShell parses each script before the package is built.

**Each `.intunewin`** is verified after it's created: HMAC, decryption and SHA256.

**Updates to AppPackager** are found through `SHA256SUMS.txt` on the latest release of `VirtualCaffeineIO/vcio-apppackager-releases` (falling back to the GitHub API, then the release page). A check that can't read anything says so instead of claiming you're up to date. The download must match `SHA256SUMS.txt` and the expected version, and must be signed by the same publisher as the running copy (Virtual Caffeine IO LLC). The running executable is renamed, never overwritten, and a failed update changes nothing.

**Releases** are built by GitHub Actions from the release commit, only after the unit tests and interface checks pass. The executable and the embedded scripts are signed with Azure Artifact Signing under the certificate `CN=Virtual Caffeine IO LLC`, the signature is verified on the build runner before packaging, and every release carries SHA256 checksums. See [docs/SIGNING.md](docs/SIGNING.md).

## Intune connection and credentials

AppPackager never sees a password. Sign-in happens in your browser with the authorization code flow and PKCE.

The automatic setup creates one single-tenant public client named *VCIO AppPackager*, with no client secret, and grants admin consent for two Microsoft Graph permissions:

| Permission | Why |
|---|---|
| `DeviceManagementApps.ReadWrite.All` | Creating and updating Intune apps, their content, assignments and supersedence, and reading install status |
| `Group.ReadBasic.All` | Read-only. Group names and basic properties for the group search, status views and the command line. No membership or group content. |

The admin sign-in used for the setup goes through *Microsoft Graph Command Line Tools* with `Application.ReadWrite.All` and `DelegatedPermissionGrant.ReadWrite.All` (and `AppRoleAssignment.ReadWrite.All` for the certificate option). Nothing from that sign-in is stored. The Azure Cloud Shell alternative runs the Azure CLI in your own portal session and prints only the tenant and application IDs, which aren't secrets.

With an account connection, the session is a refresh token encrypted with Windows DPAPI for your Windows user, in `intune-session.dat` in the data folder. *Sign out* deletes it. Publishing runs as you, with your Intune rights. `Group.ReadBasic.All` is requested on a separate token; if it hasn't been consented yet, the group search simply stays off.

With the certificate option, the same two permissions are also granted as application permissions, and AppPackager creates a self-signed certificate (6, 12 or 24 months) for your Windows user. Its RSA key is generated in the TPM when there is one, otherwise in the Windows key store, and is non-exportable. Entra ID only receives the public key. The application permission reaches every Intune app in the tenant, so track which computers hold a certificate. *Disconnect* deletes the certificate and its key from this computer; the public key stays on the registration until it expires or an admin removes it.

When AppPackager runs the publish script itself, the session is passed through an environment variable of that one process, never on the command line, and the script clears it immediately. New apps get no assignment unless you choose one. An app left incomplete by a failure or a cancel is deleted. An existing app only changes once its new content is committed.

## The package mark

Packages write `HKLM\SOFTWARE\VirtualCaffeine\AppPackager\Apps\<app>`, holding only a version and a date, so detection can tell their install apart from a copy put there some other way. A newer installed version is never downgraded. The same version of the same product (same MSI product code, or same architecture) is kept unless the package says otherwise, and an uninstall that leaves the program behind reports a failure instead of success.

## Network and privileges

There is no telemetry. AppPackager contacts:

- GitHub, for the application database, PSAppDeployToolkit, IntuneWinAppUtil and update checks;
- the vendor URL of an installer you chose to download;
- the Microsoft Store catalog, only when you search the Store or publish a Store app;
- Microsoft Entra ID and Microsoft Graph, only when you connect to Intune or publish.

It runs as a standard user. Only **Test install** and **Test uninstall**, which run a package on your own computer, ask for administrator rights.
