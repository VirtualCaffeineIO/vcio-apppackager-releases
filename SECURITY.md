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

**The application database** is signed every day by its build, with a key held in Azure Key Vault that cannot be exported (ECDSA P-256). AppPackager holds the public key and reads no database, downloaded, imported or already on this computer, without a valid signature by it (`catalog.json.gz.sig`). A database older than the one on this computer is never taken either.

**Installers from the catalog** come from the vendor URL in the winget manifest, only over https, and must match the manifest's full SHA256. A row without one isn't downloaded, and a file that doesn't match is thrown away. Switches that point at a network path, an address, an MSI transform or a patch are flagged. AppPackager also remembers the Authenticode publisher of each app's installers: when a later version is unsigned or signed by someone else, the editor asks before using it and a batch builds it but doesn't publish it.

**PSAppDeployToolkit** comes from the project's official GitHub releases. The zip of a release AppPackager knows must match its published SHA-256, and every program, library and module file of any release must carry a valid Authenticode signature from the toolkit's publisher (libraries from Microsoft or the .NET Foundation). The installed copy gets a keyed list of all its files, checked before every build together with the module and launcher signatures, so a changed or added file never ends up in a package. A copy that fails is reinstalled from the official release. A new template is also checked for structure before it replaces the working one.

**Packages** get a keyed list of every file a build wrote (`package-manifest.json`). A test on this computer, a test in Windows Sandbox and a publication only start when the folder still matches it.

**Portable mode** uses an `AppPackager-Data` folder beside the executable only when this Windows user started it with `--portable` there (the folder gets a marker only this user can make). A folder that came with a download is ignored, and a network folder is never used.

**IntuneWinAppUtil.exe** is version 1.8.7 from Microsoft's repository, taken from the commit of that release and used only when it matches the SHA-256 of that file and carries a valid signature whose organisation is exactly Microsoft Corporation. Otherwise it's deleted and the built-in packager is used. The Office Deployment Tool, cached or freshly downloaded from the Microsoft Download Center, gets the same check.

**Generated scripts** write every value you type as a single-quoted PowerShell literal, registry types, Office products and language codes only from fixed lists, and comments without anything that could end them. Windows PowerShell parses each script before the package is built.

**Each `.intunewin`** is verified after it's created: HMAC, decryption and SHA256.

**Updates to AppPackager** are found through `SHA256SUMS.txt` on the latest release of `VirtualCaffeineIO/vcio-apppackager-releases` (falling back to the GitHub API, then the release page). A check that can't read anything says so instead of claiming you're up to date. The download must match `SHA256SUMS.txt` and the expected version, and a release only installs an update that is validly signed with the certificate of Virtual Caffeine IO LLC issued by Azure Artifact Signing (subject compared exactly) and whose product name is VCIO AppPackager. Only text files next to the executable are refreshed. The running executable is renamed, never overwritten, and a failed update changes nothing.

**Releases** are built by GitHub Actions from a commit on `main`, only after the unit tests and interface checks pass. Testing runs without any secret; signing and publishing run in separate jobs of a protected environment limited to `main`. The executable and the embedded scripts are signed with Azure Artifact Signing under the certificate `CN=Virtual Caffeine IO LLC`, the signature is verified again before publishing, and every release carries SHA256 checksums. Workflow actions are pinned to commits and NuGet restores to lock files. See [docs/SIGNING.md](docs/SIGNING.md).

## Intune connection and credentials

AppPackager never sees a password. Sign-in happens in your browser with the authorization code flow and PKCE.

The automatic setup creates one single-tenant public client named *VCIO AppPackager*, with no client secret and without public client flows (no device-code sign-in), and grants admin consent for two Microsoft Graph permissions. It uses an existing registration again only when it's the one saved on this computer, or one an earlier setup made that the admin confirms after seeing its owners and certificates, and never one with a secret, web redirects, foreign certificates or other permissions:

| Permission | Why |
|---|---|
| `DeviceManagementApps.ReadWrite.All` | Creating and updating Intune apps, their content, assignments and supersedence, and reading install status |
| `Group.ReadBasic.All` | Read-only. Group names and basic properties for the group search, status views and the command line. No membership or group content. |

The admin sign-in used for the setup goes through *Microsoft Graph Command Line Tools* with `Application.ReadWrite.All` and `DelegatedPermissionGrant.ReadWrite.All` (and `AppRoleAssignment.ReadWrite.All` for the certificate option). Nothing from that sign-in is stored. The Azure Cloud Shell alternative runs the Azure CLI in your own portal session and prints only the tenant and application IDs, which aren't secrets.

With an account connection, the session is a refresh token encrypted with Windows DPAPI for your Windows user, in `intune-session.dat` in the data folder. *Sign out* deletes it. Publishing runs as you, with your Intune rights. `Group.ReadBasic.All` is requested on a separate token; if it hasn't been consented yet, the group search simply stays off.

With the certificate option, the same two permissions are also granted as application permissions, and AppPackager creates a self-signed certificate (6, 12 or 24 months) for your Windows user. Its RSA key is generated in the TPM when there is one, otherwise in the Windows key store, and is non-exportable. Entra ID only receives the public key. The application permission reaches every Intune app in the tenant, so track which computers hold a certificate. *Disconnect* removes the public key from the registration (certificates added from 1.4.1) and deletes the certificate and its key from this computer. Renewing removes the previous key once the new one works.

When AppPackager runs the publish script itself, the session is passed through an environment variable of that one process, never on the command line, and the script clears it immediately. New apps get no assignment unless you choose one. An app left incomplete by a failure or a cancel is deleted. An existing app only changes once its new content is committed.

## The package mark

Packages write `HKLM\SOFTWARE\VirtualCaffeine\AppPackager\Apps\<app>`, holding only a version and a date, so detection can tell their install apart from a copy put there some other way. A newer installed version is never downgraded. The same version of the same product (same MSI product code, or same architecture) is kept unless the package says otherwise, and an uninstall that leaves the program behind reports a failure instead of success.

## Network and privileges

There is no telemetry. AppPackager contacts:

- GitHub, for the application database, PSAppDeployToolkit, IntuneWinAppUtil and update checks;
- the vendor URL of an installer you chose to download;
- the Microsoft Store catalog, only when you search the Store or publish a Store app;
- Microsoft Entra ID and Microsoft Graph, only when you connect to Intune or publish (`VCIO_LOGIN_URL` and `VCIO_GRAPH_URL` accept Microsoft cloud hosts over https only);
- the Microsoft Download Center, only when you build a Microsoft 365 Apps package (the Office Deployment Tool).

It runs as a standard user. Only **Test install** and **Test uninstall**, which run a package on your own computer, ask for administrator rights.
