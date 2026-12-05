# Publishing to Intune

AppPackager creates the Win32 app in your tenant through Microsoft Graph: the app record, its icon, command lines, detection script, requirements and the encrypted content. You can publish from inside AppPackager, or run the `Publish-ToIntune.ps1` script that ships in every package's `Intune` folder. Both talk to Graph directly, install no PowerShell module, and store no secret. New apps are created with no assignment unless you pick one, so nothing reaches a device until you decide.

## Pick a connection

*Settings > Microsoft Intune > Connect to Intune* opens the connection window. The same window is reachable from the Intune button in the top bar, the publish dialog and a package's result card.

| Connection | Who sets it up | How publishing runs afterwards |
|---|---|---|
| Automatic with an app certificate (recommended) | An admin allowed to grant application permissions (Global Administrator or Privileged Role Administrator) | As the application, from this computer. No sign-in, no password, no secret, and no dependency on anyone's role, PIM activation or license. |
| Automatic with my account | An admin with an active role that can create app registrations | As the signed-in technician, with that person's Intune role. |
| Use an existing registration | Nobody new: an admin already connected the tenant | Paste the connection code (`VCIO-CONNECT tenant=... client=...`, from *Settings > Microsoft Intune > Copy connection code*) or type the tenant and application ID. Each technician signs in as themselves. |
| Create it with Azure Cloud Shell | An admin whose tenant blocks the automatic setup | The window shows a Bash or PowerShell command for [shell.azure.com](https://shell.azure.com). The Azure CLI is already trusted in every tenant, so there's no consent screen. Its last line is a connection code to paste back. |

<p align="center"><img src="screenshots/en/connect-shell.png" alt="The Azure Cloud Shell option" width="62%"></p>

## What the setup creates

The automatic setup signs an administrator in once, in the browser, through *Microsoft Graph Command Line Tools*, Microsoft's public app behind `Connect-MgGraph`. That sign-in asks for `Application.ReadWrite.All` and `DelegatedPermissionGrant.ReadWrite.All`, plus `AppRoleAssignment.ReadWrite.All` when you chose the certificate. It also reads the tenant's subscriptions to confirm Intune is licensed. Those tokens are used for the setup and thrown away. On the Microsoft page, choose **Accept**.

The registration it creates or repairs:

- name **VCIO AppPackager**, single tenant, tagged by the setup. A later run uses the registration saved on this computer again. Any other tagged registration is shown first (owners, certificates, creation date) and used only if you agree. One holding anything the setup never adds (a client secret, a web or single-page redirect, another tool's certificate, other permissions, other organisations) is never used: a new one is created;
- the redirect `http://localhost` for the browser sign-in, *Allow public client flows* off (no device-code or password sign-in), and no client secret;
- the Microsoft Graph permissions below, with admin consent for the whole organization.

| Permission | Type | What it's for |
|---|---|---|
| `DeviceManagementApps.ReadWrite.All` | Delegated, plus application with the certificate | Creating, updating and reading Intune apps, their content, assignments, supersedence and install status |
| `Group.ReadBasic.All` | Delegated, plus application with the certificate | The group search in the publish dialog and batch window, group names in status views, and names on the command line. Read-only, basic properties. |

`Group.ReadWrite.All` is not part of the setup and is never requested by a tenant that doesn't use app groups. When an app group is in the assignments of the publish dialog, AppPackager asks for it at that moment (incremental consent): **Approve in browser** opens the sign-in page with that one permission. An administrator can approve it there for the whole organization. If your account can't approve it (AADSTS65001, AADSTS90094, or *Need admin approval*), the dialog says an administrator must approve it once and gives the admin consent link for that permission only. With the certificate connection, the dialog reads the roles of the app token before anything is published. When `Group.ReadWrite.All` is missing, select **Approve as admin** and sign in with a Global Administrator or Privileged Role Administrator. AppPackager adds the application permission to its registration and grants it, then waits until Entra issues it (up to a minute). Nothing of that sign-in is kept, and it's needed once per tenant. The certificate setup can grant it from the start too: tick *Also allow creating app groups* (unticked by default).

A connection set up before 1.1.0 doesn't have `Group.ReadBasic.All` yet. It keeps working for everything else, and AppPackager asks for the group permission on its own token, so signing in never breaks. Until an admin consents, the publish dialog shows a hint and a consent link and accepts pasted object IDs. Running the connection setup again also adds it.

For an account connection the admin needs an active Global Administrator, Application Administrator or Cloud Application Administrator role; consenting to Graph permissions may additionally need a Global Administrator or Privileged Role Administrator. If the role comes through Privileged Identity Management, activate it first (the window links to *PIM > My roles*) and give it a minute or two. If your admin account isn't your daily one, type it under *Administrator account* and the Microsoft page opens with it. When the person running the setup can create the registration but not consent, the registration is still created and AppPackager shows the admin consent link for someone who can. The link names the two permissions; a connection code only gets a link for the registration this computer's setup made.

**The certificate.** RSA 2048, created for your Windows user, valid 6, 12 (the default) or 24 months. The key lives in the TPM when the computer has one, otherwise in the Windows key store, and is never exportable. Only the public part goes to the registration, named `VCIO AppPackager - <computer>`, and any keys other tools added are left alone. AppPackager gets tokens with a short assertion signed by that key (PS256) and proves the connection by reading one app. A new key or permission takes a minute or two to reach every Entra server, so the window waits and retries.

Because the application permission covers every Intune app in the tenant, keep track of which computers hold a certificate. *Settings > Microsoft Intune* shows its thumbprint, expiry and where the key lives. *Disconnect* removes this computer's key from the registration and deletes the certificate and its key from this computer. A certificate added before 1.4.1 can't be removed that way: an admin removes it under *App registrations > VCIO AppPackager > Certificates & secrets* (each key is named after its computer). A month before expiry AppPackager asks you to reconnect: the new certificate is added beside the current one, which keeps working until the new one has a token, and the previous key is then removed from the registration. Switching to an account connection replaces the certificate once the account works, after asking. With Microsoft Entra Workload ID, Conditional Access for workload identities can restrict where the registration signs in from. In Intune and Entra logs the actor is the application *VCIO AppPackager*.

**The account session.** After the setup you sign in with the new registration. The refresh token is kept encrypted for your Windows user with DPAPI (`intune-session.dat` in the data folder), so you don't sign in for every publish. *Sign out* deletes it.

**If the registration disappears.** AppPackager checks the registration at start and before opening any browser. If it was deleted or disabled in Entra ID, *Settings > Microsoft Intune* reports that the connection needs attention. *Connect again* runs the setup and creates a new registration; *Disconnect* clears the session, certificate and saved registration from this computer.

### Setting up the registration by hand

1. [Entra admin center](https://entra.microsoft.com) > *Entra ID > App registrations > New registration*. Any name (for example `Intune app publishing`), *this organizational directory only*.
2. Redirect URI: platform *Public client/native (mobile & desktop)*, value `http://localhost`.
3. *API permissions > Add a permission > Microsoft Graph > Delegated permissions*: `DeviceManagementApps.ReadWrite.All` (the only one the script needs) and `Group.ReadBasic.All` (optional, for AppPackager's group search).
4. *Grant admin consent*. An Application Administrator, Cloud Application Administrator or Privileged Role Administrator can do this; an Intune Administrator alone can't.
5. Leave *Authentication > Advanced settings > Allow public client flows* at **No**.
6. Copy the *Application (client) ID* and *Directory (tenant) ID* from *Overview* into *Settings > Microsoft Intune > Or type the registration by hand*.

There's no client secret. Permissions are delegated, so the script can never do more than the person signed in.

### When the setup fails

The window marks the failed step and lists likely causes with a button for each. *Copy details* puts the step, code and message on the clipboard for a ticket, and Entra ID *Sign-in logs* (application *Microsoft Graph Command Line Tools*) show Microsoft's side.

| What Microsoft returned | Likely cause | What to do |
|---|---|---|
| Sign-in cancelled (`access_denied`, `cancel`) | The consent screen was closed | Try again and choose *Accept* |
| | "Need admin approval" appeared, meaning no active admin role | Activate the role in PIM, or use another account |
| | The page returned without asking anything: the tenant blocks *Microsoft Graph Command Line Tools*, or that app hit its permission limit | Use Azure Cloud Shell |
| No role to create registrations | Signed in, but the account can't create applications | Activate a role in PIM, use another account, or use Cloud Shell |
| AADSTS53003 | Conditional Access blocked the sign-in | Use a compliant device, or ask for an exception |
| AADSTS50105, AADSTS7000112 | *Microsoft Graph Command Line Tools* is disabled or requires assignment | Use Azure Cloud Shell |
| Consent missing | The registration exists but this admin can't approve Graph permissions | *Open consent link* or *Copy link* for a Global Administrator |

## The publish script

Every package carries `Intune\Publish-ToIntune.ps1`. It reads `intune-app.json` and the `.intunewin` next to it. You need Windows PowerShell 5.1 or PowerShell 7, an account allowed to create Intune apps (Intune Administrator, for example), and a registration in your tenant. Microsoft retired the shared *Microsoft Intune PowerShell* app, so each tenant uses its own.

```powershell
cd "<Packages>\<App>_<Version>\Intune"

# Check the files and show what would be sent, without connecting
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -ValidateOnly

# Publish; a browser opens for the sign-in
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId 00000000-0000-0000-0000-000000000000

# Publish as the application, with this computer's certificate
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId <id> -CertificateThumbprint <thumbprint>

# A new version of an existing app (its assignments stay)
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId <id> -IfExists Update

# Required for two pilot groups, kiosks excluded
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId <id> -AssignIntent required -AssignTo Group -GroupId <pilot id>,<ring 1 id> -ExcludeGroupId <kiosk id>

# Required for all devices except kiosks
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId <id> -AssignIntent required -AssignTo AllDevices -ExcludeGroupId <kiosk id>

# A new app that supersedes the previous version, required for the pilot
powershell -ExecutionPolicy Bypass -File .\Publish-ToIntune.ps1 -TenantId contoso.onmicrosoft.com -ClientId <id> -IfExists Supersede -AssignIntent required -AssignTo Group -GroupId <pilot id>
```

| Parameter | Effect |
|---|---|
| `-ValidateOnly` | Checks files and values and sends nothing |
| `-CertificateThumbprint` | Connects as the application with that certificate instead of a user |
| `-DeviceCode` | No longer supported (from 1.4.1 the registration doesn't allow device-code sign-in). Use the browser. |
| `-IfExists Ask\|Fail\|Update\|Supersede\|CreateNew` | What to do when an app with this name exists, or (if none) an app of the same product under another name, found by the package mark in its notes. `Ask` is the default and prompts; with `-Force` it stops instead. `Update` replaces content and settings and keeps assignments. `Supersede` creates a new app that supersedes the newest match. |
| `-SupersedenceType Update\|Replace` | With `Supersede`: `Update` (default) installs over the earlier version, `Replace` has Intune uninstall it first |
| `-AppId <id>` | The app to update or supersede, skipping the lookup by name |
| `-AssignIntent none\|available\|required` | Assignment for an app this run creates. Default `none`. An updated app keeps its own assignments. |
| `-AssignTo AllUsers\|AllDevices\|Group` | Target. Intune has no *available* for all devices. |
| `-GroupId` | With `Group`: one or more object IDs, comma-separated |
| `-ExcludeGroupId` | Object IDs to exclude, comma-separated. Works with every target and uses the same intent. A group can't be both included and excluded. |
| `-Force` | No confirmation prompts |
| `-GraphUrl`, `-LoginUrl` | National cloud endpoints (Microsoft hosts over https only) |

What a run does:

1. Reads `intune-app.json`, checks the files are there, that the `.intunewin` still matches the SHA256 recorded at build time, and that its `Detection.xml` carries the encryption data.
2. Signs in: authorization code with PKCE in the browser, answered on a local port (only the answer carrying this sign-in's state counts), or the certificate.
3. Looks for an app with exactly this name, then for an app of the same product under a different name (the `VCIO package mark: ...` line in its notes). It warns when you create a second app of a product anyway, since two such apps on the same devices fight over Windows Installer and satisfy each other's detection. Inside AppPackager the list matches the app name as a whole word, so "Git 2.45" matches and "GitHub Desktop" doesn't; only an exact name is preselected, and an app AppPackager didn't create is updated only if you choose it.
4. Creates the app and a content version, uploads the encrypted content in blocks, commits it, and waits for Intune to confirm. Throttling and transient errors are retried.
5. Deletes the app again if anything fails after it was created, so no empty entries are left behind.
6. With `Supersede`, links the new app to the earlier one once its content is active. A refused link leaves the new app published and says why.
7. Assigns it, if asked: one row per target group (or all users, or all devices) with the package's notification and restart settings, and one exclusion row per excluded group, all with the same intent.
8. Writes `publish-result.json` with the status (`published`, `failed`, `cancelled`), app ID, admin center link, supersedence and any error. Exit code 0 means published or validated, 1 failed, 2 cancelled.

Then open the link, or *Apps > Windows* in the [Intune admin center](https://intune.microsoft.com), check the app, and assign it to a pilot group before going wide.

Inside AppPackager a package is tested or published only when its files are exactly what a build on this computer, by your Windows user, wrote (`package-manifest.json`, keyed with a secret of your user). A package folder that came from a share, a sync or an email, or was changed after the build, has to be built again. The same script runs in the background with the session handed over, so there's no PowerShell window and no second sign-in, and the dialog shows each step, the upload percentage and time remaining.

## Update or supersede

When Intune already has an earlier version:

| | Update the existing app | New app that supersedes it |
|---|---|---|
| Result | The existing app gets new content and settings immediately | A second app, linked to the earlier one |
| Which devices move | Every device the app is assigned to, at its next check-in | Only devices the new app is assigned to |
| Rollback | Publish the earlier package again | Unassign the new app; the old one is still there |
| Assignments | Kept, plus what you add in the publish dialog (and minus what you remove there) | Whatever you chose while publishing, or none |

Supersedence follows Intune's rules ([Microsoft Learn](https://learn.microsoft.com/intune/app-management/deployment/configure-win32-supersedence)):

- The new app only acts where it's assigned. There, it supersedes the earlier version whether or not that one is assigned too.
- **Update** installs over the earlier version, and AppPackager packages remove earlier versions themselves according to the existing-versions setting. **Replace** (*Uninstall first*) has Intune run the earlier app's uninstall command first, even on devices where the earlier app isn't assigned.
- With an *available* assignment, Company Portal shows only the new app.
- A chain (A superseded by B, B by C) ends at its last app, and Intune allows at most 10 apps per chain. Unassign and delete versions nobody runs any more.
- With an account connection, linking apps needs the Intune *Mobile apps > Relate* permission, which Intune Administrator and Application Manager have. The certificate's application permission covers it.

When the same version is already in Intune there's nothing to supersede: the script stops and publishes nothing (update that app instead, after the check for changes made in Intune).

The publish dialog lists apps with this name and, through the package mark, apps of the same product under another name. Each has *Update*, and the newest earlier version has *New app that supersedes*. Choosing *Update* shows that app's assignments in the editor, marked *in Intune now*. Whatever you add goes on top of them, and **Remove** takes one off the app. AppPackager reads the assignments again right after publishing and writes the whole list back, because Intune's assign action replaces every assignment of the app. Rows it keeps are written exactly as they were read (filters, deadlines, notifications). Assignments that come from a policy set are shown but not changed: edit those in Intune. Creating a second app with the same name asks for confirmation first. The batch window and `--if-exists Supersede` supersede the newest app with the same name. If Intune refuses the link, add it in the admin center under the new app's *Properties > Supersedence*.

## Status in Intune

*Status in Intune* on a published package's result card, and *Status* in the package library, read with this computer's connection and change nothing. They show:

- counts of devices installed, failed, pending, not installed and not applicable, each clickable as a filter, plus search by device, user or error;
- the assignments, with group names where `Group.ReadBasic.All` is granted or the group was saved on this computer, and the supersedence;
- every device, failures first, with the error code and its usual meaning. Examples: `0x87D1041C` not detected after install, `0x87D30067` content staging or decryption error, `0x80070642` user deferred, `1638` newer version present, `3010` restart pending, and `60008`, `60012`, `69001`, `69002` from PSAppDeployToolkit and AppPackager.

The device list comes from Intune's report functions (`retrieveDeviceAppInstallationStatusReport`, or the older `getDeviceInstallStatusReport`, following `@odata.nextLink`), or failing that from an export of the documented `DeviceInstallStatusByApp` report. Devices appear after their next check-in, as in the admin center. *Copy report* gives a tab-separated table; *Export CSV* writes an RFC 4180 file.

## Batches and Microsoft Store apps

The batch window publishes each package as soon as it's built, inside AppPackager, with this computer's connection. It offers the same same-name choices and the same assignment options as the publish dialog, including group search and exclusions, confirms the tenant and assignment before starting, retries a failed publish on its own, and exports a CSV report. From the command line:

```powershell
VCIOAppPackager.exe --batch 7zip.7zip,VideoLAN.VLC --mode Silent --publish --assign required --assign-to Group --group "Pilot devices,<group id>" --exclude-group Kiosks
VCIOAppPackager.exe --batch @workstations.vciobatch.json
```

Group names are looked up in Entra ID and must match exactly one group; otherwise the run stops before anything is built.

Microsoft Store apps found in the catalog (by name, or a product ID like `9PM860492SZD` for Microsoft PC Manager) aren't packaged. They're created as **Microsoft Store app (new)**, Graph type `winGetApp`, which exists only on the Graph beta endpoint. Intune installs them from the Store and keeps them current, with the Store description and logo. UWP and MSIX apps install in the system context; a Store Win32 app that only installs per user goes in the user context. If an app with the same product ID exists, it's kept, refreshed (texts and logo, assignments untouched) or created again, as you choose. The create request is never repeated: after a timeout or a 5xx answer AppPackager looks for the app by product ID instead, so a lost response can't leave a duplicate.

Assignments AppPackager creates follow the package's installation type. A silent package hides Intune's toasts (`hideAll`) and sets restart behavior to *No specific action*; a package that notifies shows them (`showAll`). Assignments that already exist keep their own settings.

## Troubleshooting

| Message | What to check |
|---|---|
| `AADSTS65001`, `AADSTS90094` | No admin consent for `DeviceManagementApps.ReadWrite.All`. An Application Administrator, Cloud Application Administrator or Privileged Role Administrator can grant it. A missing consent for `Group.ReadBasic.All` only disables group search, and the dialog offers the link. |
| `AADSTS50011` | Add the *Mobile and desktop applications* platform with exactly `http://localhost` |
| `AADSTS7000218`, or a request for a client secret | The registration has no *Mobile and desktop applications* platform with `http://localhost`: add it |
| `AADSTS700016`, `AADSTS90002` | Wrong application ID or tenant |
| `AADSTS53003` | Conditional Access blocked the sign-in |
| `AADSTS700027` | This computer's certificate isn't on the registration, or was added seconds ago. Wait a minute or connect with the certificate again. |
| `AADSTS700024` | The computer's clock is wrong |
| Sign-in not completed within 5 minutes | The browser was closed; run again |
| HTTP 401 `UnknownError` from Intune, any connection | The tenant has no active Intune subscription (none, only *Basic Mobility and Security*, or an expired trial). The setup checks this; for older connections use **Check the subscription** in Settings or the publish dialog. An admin activates *Microsoft Intune Plan 1* or its trial in the Microsoft 365 admin center. |
| HTTP 401 or 403 `Forbidden` from Intune | Graph accepted the token but Intune refused it. Check the subscription first. With an account: an Intune role must be active right now (activate it in PIM), and the account needs an Intune license unless *Allow access to unlicensed admins* is on (*Tenant administration > Roles > Administrator licensing*). The certificate connection doesn't depend on any of that. |
| "An app named ... already exists" | Use `-IfExists Update`, `Supersede` or `CreateNew`. Company Portal shows only one of two apps with the same name. |
| The `.intunewin` doesn't match its SHA256 | The file changed after the build; build the package again |
| Published, but the supersedence failed | The app is complete without the link. The chain is too long or the account lacks *Relate*: delete versions nobody runs, or add the link in the admin center. |
| "Intune did not let this connection read the install report" | Use *Device install status* on the app in the admin center. Assignments and supersedence still show. |
| "A group is both included and excluded" | Remove it from one list; Intune would apply the exclusion |
| A group name matches no group, or several | Check the spelling, or pass the object ID. Several groups can share a display name. |
