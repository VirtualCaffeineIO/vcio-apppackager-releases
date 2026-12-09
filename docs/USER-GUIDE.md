# VCIO AppPackager user guide

This guide follows one package from start to finish: the 7-Zip MSI, packaged for a made-up company called Contoso, tested, and published to Intune. Every step of the editor and every field of the publish dialog has its own section, and the reference sections after them cover batch packaging, the package library, settings, the command line and troubleshooting.

The **?** beside a label in AppPackager explains it in a sentence or two. Hover over it, or click it to keep it open with a link to the matching section of this guide.

Jump to: [Setup](#setup) · [The window](#the-window) · [Walkthrough](#walkthrough-7-zip-for-contoso) · [Editor](#the-editor-step-by-step) · [Testing](#testing-a-package) · [Intune](#getting-it-into-intune) · [Batches](#many-apps-at-once) · [Library](#the-package-library) · [Settings](#settings-reference) · [Updates](#keeping-apppackager-current) · [Command line](#command-line) · [Problems](#when-something-goes-wrong)

## Setup

Download `VCIO-AppPackager-<version>-win-x64.zip` from the [latest release](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/releases/latest), unzip it, and run `VCIOAppPackager.exe`. The .NET runtime ships inside the executable. If you want to check the download, compare it with `SHA256SUMS.txt` from the same release.

Releases are code-signed by Virtual Caffeine IO LLC. If SmartScreen still shows *Windows protected your PC* (a new signing certificate takes a while to build reputation), choose **More info > Run anyway**. Smart App Control and App Control for Business policies are covered in [SIGNING.md](SIGNING.md).

The first start downloads three things and verifies each one:

- the application database, rebuilt every day from winget-pkgs and signed by VirtualCaffeine (AppPackager uses no database without that signature);
- the PSAppDeployToolkit 4 template, accepted only with a valid Authenticode signature;
- Microsoft's IntuneWinAppUtil 1.8.7, checked against the file Microsoft published and its signature. It's optional: AppPackager has its own packager that produces the same `.intunewin`.

![First start, every dependency downloaded and verified](screenshots/en/setup.png)

The first time you run the downloaded `VCIOAppPackager.exe`, it offers to install itself for your user: the executable goes to `%LOCALAPPDATA%\Programs\VCIO AppPackager`, with a Start menu entry and an *Installed apps* entry, and no administrator rights are needed. When a later download is newer than the installed copy, it offers to update it; when it is not, it offers to open the installed copy. If you choose **Run this copy**, it still uses the same settings and Intune connection as the installed copy, kept in `%LOCALAPPDATA%\VirtualCaffeine\AppPackager`.

To run fully portable, with everything in `AppPackager-Data` beside the executable (for a USB stick, say), start it once with `--portable`. From then on that copy stays portable for your Windows user. An `AppPackager-Data` folder that came with a download, or one made before 1.4.1, is ignored until you start the copy once with `--portable`, and a network folder is never used.

## The window

The top bar holds the six pages (Home, Catalog, Editor, Packages, Microsoft 365, Settings), the catalog search, the Intune connection state and the light/dark switch. On a narrow window the page tabs shrink to icons. The status bar at the bottom shows what AppPackager is doing, the size and date of the application database with a refresh button, and the version.

### Home

![Home](screenshots/en/home.png)

Home starts with the two ways in, **Search the catalog** and **Package an installer**. You can also drop an `.msi` or `.exe` anywhere on the window. Below them is a strip with four numbers (apps in the database, packages built, the PSAppDeployToolkit version, the Intune connection), each of which opens its page. Notices show up above the strip when something needs you: a new AppPackager version, a newer toolkit, or packages whose app has a newer version in the database. Recent packages reopen with one click.

![The editor in the dark theme](screenshots/en/application-dark.png)

Keyboard: **Ctrl+1** to **Ctrl+6** switch pages, **Ctrl+K** jumps to the search (on a narrow window, which has no search box in the top bar, it opens the catalog search), **Ctrl+N** starts a package, **Ctrl+O** opens a project, **Ctrl+S** and **Ctrl+Shift+S** save, **F5** builds.

## Walkthrough: 7-Zip for Contoso

### Find the app

![The catalog with 7-Zip selected](screenshots/en/catalog.png)

Type a name, publisher or winget ID in the catalog.

#### Catalog filters

The filters narrow it to curated apps, MSI or EXE. **Supported only** (on by default) hides MSIX, ZIP and portable apps, which can't be packaged this way, and apps whose download link is dead. The database checks every vendor link daily and falls back to the last version with a working link, and the line above the results says how many entries the filter hid.

Selecting 7-Zip shows every installer winget knows about, with architecture, type, scope, language and the silent switches AppPackager will use, plus the license, dependencies and the curated notes. About 175 enterprise apps carry curated data: the processes to close, the name they register in *Installed apps*, silent install and uninstall switches. Click the winget ID to copy it.

#### Verified in the lab, curated or community

A badge on every catalog app, and on the installer step of the editor, says how far its data was checked:

- **Installer verified in the lab**: this exact installer (version, architecture, scope, SHA-256 and type) installed, was detected, worked and uninstalled cleanly in the shared test lab, and the result was approved. It follows the installer you select: another architecture or scope of the same app shows its own badge. In the editor it shows only when the file's SHA-256 is the one that was tested. It lasts 30 days after the test, and goes away sooner when a newer version arrives or a later test fails. Hover over it for the date and who approved it. It covers the installer, not a package built from it.
- **Verified 26.00 on Dec 10, 2026**: that version passed a test (Windows Sandbox or a real device) and the result was approved by hand. Hover over it for where and by whom.
- **Tested 26.00, out of date**: the test is more than six months old, or the app is two major versions further. Test it again before you trust it.
- **Curated**: names, processes and switches were set by hand from the vendor's documentation. No lab result is approved for this installer yet.
- **Not verified: community listing**: only what the winget manifest says.

Whatever the badge says, test a package in Sandbox and with a pilot group before it reaches customers.

**Download and package** fetches the installer from the vendor's own URL, compares its SHA256 with the winget manifest, and opens the editor with everything it could fill in. **Add to batch** queues the app for [batch packaging](#many-apps-at-once) instead, and **Load kit** opens a saved `.vciobatch.json` selection.

#### Microsoft Store apps

The same search also queries the Microsoft Store live, by name or product ID such as `9PM860492SZD`. Store apps aren't packaged. They're created in Intune as **Microsoft Store app (new)**, which Intune installs from the Store and keeps updated, either one at a time or in a batch.

The editor opens with everything it could fill in. The next section covers each of its steps.

## The editor, step by step

The editor runs in eight steps. The header shows the app, the project file and whether it's saved. **Back**, **Next** and the step bar move around, and the last step checks everything again before building. The **?** beside a field explains it in a sentence or two and links to its section here.

### Installer step

Drop the file, browse to it, or pick it from the catalog. AppPackager reads the MSI properties or identifies the setup technology (Inno Setup, NSIS, WiX Burn, InstallShield and others), checks the digital signature, and looks the file up in the database by SHA256, product code or name. A match fills in switches, processes, detection and uninstall data.

![Installer step](screenshots/en/installer.png)

#### Include every file of the installer folder

Off by default: only the installer goes into the package. Turn it on when the setup needs files beside it, such as `.cab` files, an `.mst` transform or a configuration file. Everything in the folder is then packed into the `.intunewin` and uploaded, so keep the folder clean.

### Application step

![Application step](screenshots/en/application.png)

#### Name, version and publisher

Filled in from the installer and the database. The name is what Intune and Company Portal show, and it carries no version number because the version has its own field. Keep the name the same for every version of an app: the publish dialog finds the app to update by this name. The version goes to Intune's version field and to detection when a minimum version is required (see [Detection step](#detection-step)), so a wrong version makes Intune install again or skip devices.

#### Architecture

| Choice | Devices that get the app |
| --- | --- |
| 64-bit (x64) | 64-bit Windows only |
| 32-bit (x86) or Any | 32-bit and 64-bit Windows |
| ARM64 | ARM devices only |

It becomes the architecture requirement in Intune. A device that doesn't match shows the app as not applicable.

#### Silent installation switches

An MSI installs silently by itself (`/qn REBOOT=ReallySuppress`), so type only extra properties such as `ALLUSERS=1`. An `.exe` needs the switches its setup technology uses, for example `/S` for NSIS, `/VERYSILENT /NORESTART` for Inno Setup, `/quiet /norestart` for WiX. Without them the setup waits for a click nobody makes, and Intune gives up after its install time limit (60 minutes by default). When you're not sure, [test in Sandbox](#testing-a-package).

#### Install for

**System** (recommended) installs once for the whole computer as SYSTEM, the right choice for anything under Program Files. **User** installs into the signed-in user's profile. Use it only for installers made for per-user installs; Intune runs it only while that user is signed in.

#### Applications that must be closed

Executable names without `.exe`, separated by commas, for example `7zFM, 7zG`. **Pick from running...** lists what's open on this computer. If one of them is running when the package starts, the user is warned and it's closed after the countdown (with notification) or closed right away (silent). See [Closing applications](#closing-applications).

#### Information for Intune

Description, website, privacy URL, developer, owner and notes: what Company Portal and the Intune admin center show. All optional. Developer defaults to the publisher and owner to your company.

![Intune details at the end of the application step](screenshots/en/metadata.png)

#### Application icon

The Company Portal icon, taken from the installer or the installed program (never a generic setup icon). Replace it with a PNG when it comes out blurry.

#### Minimum operating system

The oldest Windows version the app installs on. It becomes an Intune requirement, so older devices show the app as not applicable instead of failing.

#### Child processes and exit codes

**Wait for the installer's child processes** is for setups that start another installer and exit at once. With it on, the package waits for those processes too, so detection doesn't run before the app is really there. Leave it off unless detection fails right after an install that worked.

**Extra exit codes treated as success** are codes the vendor documents as success besides 0, 1641 and 3010, which are already handled. Without them, Intune reports a failure for an install that worked.

### Experience step

![Experience step](screenshots/en/experience.png)

#### Type of installation

| Type | On the device |
| --- | --- |
| With notification | When someone is signed in, the package shows its windows (an app is about to close, progress, done) and Intune shows its toasts. During Autopilot or with nobody signed in it runs silently. |
| Silent | No windows and no Intune toasts. Intune doesn't restart the device or ask for a restart. Listed apps that are open get closed. |

Installs can't be deferred, and Intune's toasts follow the installation type. The preview beside the settings draws the real PSAppDeployToolkit 4 dialog with your logo, colours and the user's language, for each moment: **App open**, **App closed**, **Last notice**, and **When it finishes**.

#### Closing applications

The countdown before a listed app is closed (0 waits for the user to click), whether the app is blocked from starting while the package runs, and whether free disk space is checked first. The window only appears when a listed app is open.

#### Custom messages

Your own texts for the welcome, progress and completion windows. Leave a field empty to use PSAppDeployToolkit's default, which is translated into the user's language (or no final message).

![Experience step, messages and restart](screenshots/en/experience-end.png)

#### Restart

Turn on **Ask to restart at the end** only for apps that need it. The user is asked when the install finishes, and the device restarts by itself when the countdown runs out.

### Actions step

![Actions step](screenshots/en/actions.png)

#### Dependencies

Packages the winget manifest of the app declares, such as a Visual C++ runtime. **Include** downloads each one, checks its SHA256, ships it inside the package and installs it before the app. Skip it when the runtime already reaches every device another way.

#### Custom actions

Eighteen ready-made actions, each pinned to a phase: before install, after install, before uninstall or after uninstall. They cover:

- other software: put a dependency in first, or take another app out;
- files: copy them (into every user profile if needed), unpack a `.zip`, delete files and folders, add or delete shortcuts;
- registry: write or delete values, `HKCU` included for every existing profile plus the Default profile (through `Invoke-ADTAllUsersRegistryAction`), or import a `.reg` file;
- system: stop processes, stop or start a service and change how it starts, turn off a scheduled task, set environment variables;
- anything else: run a program or a PowerShell snippet, show a message, pause.

Double-click an action to edit it, and type in the picker to filter. Files an action needs are packed into `SupportFiles`.

#### Extra files

Files that travel with the package: licences, settings, fonts. They go to `SupportFiles`; add an action to copy or install them where they belong.

### Existing copies step

![Existing copies step](screenshots/en/uninstall.png)

#### Versions already installed

The box at the top of the step says in one sentence what the package does on each device: what it uninstalls, what it keeps and what it installs.

What the package does with versions already on the device:

- install over what is there (the default). Most setups upgrade in place this way and keep the app's data, settings and enrollment. A newer version already there is kept, so a self-updated app is never downgraded;
- remove older versions and the same version first, but keep a newer one;
- remove every installed version first (older, same or newer), a clean reinstall.

Removing first can lose data or settings the app keeps outside the user profile, so the build asks you to confirm it. Apps the catalog protects (databases such as MariaDB, VPN clients, remote access tools and agents, shared runtimes such as Visual C++, .NET and WebView2) can't be removed first at all. Apps the catalog advises not to remove, such as self-updating browsers, are removed anyway when you choose a removal, with a note in the log.

Before 1.6.6 the default was to remove older versions first. 1.6.6 changes the company default to install over once; set it again in Settings if you want it back.

#### If the removal fails

**If the removal fails, install over the existing copy anyway** is off by default. Off, a copy that survives removal stops the install with an error, the log names it, and Intune reports a failure, so you never end up with two versions side by side. On, the new version goes in over it. Removal covers every copy found, the same version included: MSIs by product code, `.exe` installs by the switches you typed, the quiet uninstall command the program registered, or (as a last resort) the Inno Setup and NSIS switches detected on the device.

#### Reinstall where already installed

**Reinstall also where the app is already installed** is also off by default. Every package of an app writes the same mark, so a device where an earlier package installed the required version looks installed to Intune, and Intune never runs the new package there. Turned on, Intune runs the package once on every assigned device, which applies the removal choice above and installs again. The round starts when you turn the option on; rebuilding doesn't start another round. For a new round, turn it off and on again. It needs [the package mark](#the-package-mark).

#### Program name in Installed apps

The name as it appears in *Settings > Apps > Installed apps*, with `*` as a wildcard (`7-Zip*` finds `7-Zip 24.08 (x64)` and `7-Zip 26.06 (x64)`). Removal and detection both look for it, so a name that's too broad can remove the wrong program. **Show matches on this PC** lists what it matches here.

#### Leave alone and publisher

A wildcard name often catches more than the app: `Microsoft Visual Studio Code*` also matches VS Code Insiders, and `7-Zip*` matches 7-Zip ZS. **Leave alone** lists names the package never uninstalls, never keeps in place of this app and never counts for the detection, separated by semicolons (`*Insiders*; Microsoft Visual Studio Code CLI*`). For catalog apps it's filled in for you: the curated list plus every other catalog app the name would match.

**Publisher of the installed copies** is a second check. A program found by name with another publisher is left alone and the log says so; one that registered no publisher still counts. Catalog apps and MSI installers fill it in. Leave it empty if the vendor changes its publisher name between versions.

The yellow warning under the name lists catalog apps the name still matches. It's repeated on the build step, and the build asks before it goes ahead.

#### Uninstall switches

An MSI uninstalls by product code (`msiexec /x`) with no switches. For an `.exe`, type the uninstaller's silent switch, such as `/S` or `/VERYSILENT`. Left empty, the quiet uninstall the program registered is used, then the Inno Setup or NSIS switch when the setup is one of those.

### Detection step

Intune runs the rule before and after installing. Detect by name and minimum version in *Installed apps* (the recommended option), by MSI product code, or by a file with an optional minimum version (environment variables work, for example `%ProgramFiles%\7-Zip\7zFM.exe`). Keep **Require a version equal to or higher than** on, so devices with an older copy get the update.

A rule that doesn't match after a good install makes Intune report a failure (`0x87D1041C`). **Test on this computer** runs the rule locally; **View the script** shows exactly what Intune will run.

![Detection step](screenshots/en/detection.png)

#### The package mark

With **Require the mark of this package**, the package writes `HKLM\SOFTWARE\VirtualCaffeine\AppPackager\Apps\<app>` when it finishes and the rule requires that key. A copy someone installed by hand, or with another tool, then counts as missing and gets your package, which deals with it as set on the [existing copies step](#existing-copies-step). A copy from an earlier package of this app already has the mark. To reinstall there too, use [Reinstall where already installed](#reinstall-where-already-installed).

### Branding step

Company name, logo, accent colour and author for the package's windows. **Save as the company default** makes these the starting point for new packages.

![Branding step](screenshots/en/branding.png)

#### Dialog style and language

**Fluent** is the rounded PSAppDeployToolkit 4 window with your accent colour on the buttons; **Classic** looks like a standard Windows dialog. The language is automatic (each user's Windows language) unless you pick one.

#### Logs for Intune diagnostics

**Write the PSAppDeployToolkit logs to the Intune Management Extension folder** puts the package logs where *Collect diagnostics* in Intune picks them up, together with Intune's own logs. Recommended: you can read why an install failed without touching the device.

### Build step

The review lists every choice and warns about anything risky, such as an `.exe` with no silent switches. **Generate package** or **F5** builds it, with a real percentage and time remaining, including for the `.intunewin` step, which is the slowest.

![Review before building](screenshots/en/review.png)

![Build progress](screenshots/en/progress.png)

#### Publish when done

**Publish to Intune when done** opens the publish dialog as soon as the package is built.

#### Built-in packager

**Use the built-in packager** makes the `.intunewin` with AppPackager's own packager instead of Microsoft's IntuneWinAppUtil. The result is the same. It also takes over by itself when Microsoft's tool fails, for example on very long paths.

### The finished package

The result for 7-Zip:

```
<Packages>\7-Zip_26.06\
  Package\        PSAppDeployToolkit, Invoke-AppDeployToolkit.ps1, Files\ (the installer)
  Intune\         7-Zip_26.06.intunewin, Detection_*.ps1, instructions (HTML and TXT), intune-app.json, Publish-ToIntune.ps1
  Sandbox\        the Windows Sandbox test
  project.json    every option, for reopening or rebuilding
  build.log
  package-manifest.json   what the build wrote, for the checks before tests and publishing
```

![The finished package](screenshots/en/generated.png)

The result card shows the install and uninstall commands, the `.intunewin` SHA256, **Publish now** when you're connected, **Open folder**, **Intune instructions** (every field, for entering by hand) and the tests. Change anything afterwards and the editor marks the package outdated and disables publishing and testing until you build again. The same goes for the files: tests and publishing only start when the package folder still holds exactly what your build wrote, so a package copied from a share, a sync or an email, or edited by hand, is built again first.

## Testing a package

Three checks run before anything reaches a device:

- **Test on this computer**, on the detection step, runs the detection rule locally.
- **Test in Sandbox** starts Windows Sandbox, installs the package as SYSTEM, runs detection, and brings the result and the logs back. Your own machine isn't touched. Sandbox needs Windows Pro, Enterprise or Education, and AppPackager offers to turn the feature on.
- **Test install** and **Test uninstall** run the package on this computer as administrator, with the real dialogs.

After that, assign to a pilot group before anything broad.

### Share the result

When a Sandbox install passes, the test also records what it saw: the name the app registered in *Installed apps*, its publisher, and the programs in its folder. **Share the result** beside the result shows that, saves it in the `curation-proposals` folder of the data folder, and can open a public issue with the values filled in. It's only a proposal: nothing in the catalog or in your package changes. A person reviews it, edits the curated data by hand and the catalog checks run on it before the app can show **Verified**.

## Getting it into Intune

### Connecting

**Settings > Microsoft Intune > Connect to Intune** opens the connection window.

![Ways to connect](screenshots/en/connection.png)

#### Automatic with my account

Sign in as an administrator in the browser (PKCE, so AppPackager never sees a password). It creates the single-tenant registration *VCIO AppPackager* with two delegated permissions, `DeviceManagementApps.ReadWrite.All` and `Group.ReadBasic.All` (read-only, for the group search), grants admin consent, and connects you. Publishing then runs as you, under your Intune role.

#### Automatic with an app certificate

Same registration, plus the same two permissions as application permissions and a certificate stored on this computer, its key in the TPM when there is one and never exportable, valid 6, 12 or 24 months. Publishing then needs no user: no PIM activation, no personal role, which suits scheduled batches. **Also allow creating app groups** (off by default) adds `Group.ReadWrite.All` in the same step; see [Permission to create groups](#permission-to-create-groups).

#### Use an existing registration

Paste the connection code another admin shared, or type the tenant ID and application ID. Each technician signs in with their own account.

#### Create it with Azure Cloud Shell

For tenants that block the automatic setup, the same registration is created with the Azure CLI of your portal session.

![Setup in progress](screenshots/en/connect-progress.png)

![Connected](screenshots/en/connect-done.png)

If something fails, the window explains the likely cause and the fix: role not active in PIM, consent cancelled, no Intune license, registration deleted.

![A failed connection explained](screenshots/en/connect-failed.png)

### Tenants

AppPackager can publish to several tenants: your own and each customer's. Each tenant keeps its own connection (account or certificate), its own certificate, its App groups settings, its saved groups and a colour. Switching signs nobody out.

**Which tenant am I on?** The top bar shows the tenant in use by its name, with its colour beside it, on every page. The publish dialog repeats it (*Tenant: Contoso*), and so do the batch confirmation and the In Intune page. When a package was last published to another tenant of this computer, publishing asks before it goes to this one.

![The tenants menu of the top bar](screenshots/en/tenant-menu.png)

**Switch or add a tenant.** Click the tenant box in the top bar: every tenant is listed with its domain and status, a tick on the one in use. Pick one to switch. **Add tenant...** runs the [connection setup](#connecting) for a new tenant: an administrator of that tenant signs in once. The tenant you were on stays as it is, and if the setup is cancelled you're back on it.

**Settings > Microsoft Intune** lists the tenants at the top: name, domain, connection (account or app certificate) and status, which is one of:

- connected, with the certificate's end date;
- signed in, or sign-in needed;
- certificate expires in N days, expired, or missing on this computer;
- a connection problem, explained in the card below.

**Switch**, **Rename** (the name shown everywhere; the domain stays) and **Remove** are on each row, and the colour dot changes the colour. **Remove** deletes that tenant's session, its certificate and that key in Entra ID, and the registration saved here, then the tenant used before it becomes the one in use. Packages stay where they are.

![Settings, the tenants of this computer](screenshots/en/intune.png)

A computer that was connected before 1.6.5 keeps its connection as its first tenant.

### Publishing

![The publish dialog](screenshots/en/publish.png)

The **?** beside a label explains it, as everywhere in AppPackager.

![A help bubble, opened with a click](screenshots/en/help-bubble.png)

#### App with the same name

*Ask* lists the tenant's apps with this name. Update one (it gets the new content immediately and keeps its assignments), create a new app that supersedes the earlier version, or create a separate app. Only an exact name match is preselected. Choosing Update shows the app's current assignments in the editor, marked *in Intune now*: what you add is added to them and **Remove** takes one off. A second app with the same name asks for confirmation first. When publishing is done, the card under the package says which app was updated (its version before and the date it was created) and which assignments were added or removed.

![Updating an app: its assignments marked in Intune now, one app group to add](screenshots/en/publish-update.png)

#### Same product, different name

The package mark is written into the Intune app's notes, so an app of the same product under another name appears in the list too. Creating a second one asks for confirmation, because two apps of one product assigned to the same devices fight over Windows Installer and one satisfies the other's detection.

#### First publish of a package

The first time a package is published, a blue note says that devices which already have the app, installed some other way, install it once more. The detection looks for [the package mark](#the-package-mark), which only this package writes, so Intune runs the package there; that is how the package takes those copies over. To accept those copies as they are, turn off the package mark on the Detection step before you build.

If you switch tenant while a publish runs in its own PowerShell window, AppPackager writes no app groups, assignments or drift record when it finishes, and says so: switch back and set them in **In Intune**.

#### Assignments

Right under what happens to an app of the same name. For each intent (**Required**, **Available**, **Uninstall**) add any mix of **All users**, **All devices**, **Group...** (find groups by typing part of the name, pick one used before, or paste an object ID) and **New app group**, and **Exclude a group...** from that intent. Intune allows one intent per target, so a group, all users or all devices used once can't be added to another intent. Nothing added means the app is published unassigned, the recommended default. When users and devices are both targeted with excluded groups, a warning reminds you that Intune applies an excluded group only to its own kind. A broad *required* assignment asks for confirmation. A connection set up before 1.1.0 needs a one-time admin consent for `Group.ReadBasic.All` before search works; until then the dialog offers the consent link, and object IDs still work.

![Assignments: all devices, a found group, an exclusion and app groups](screenshots/en/publish-assignments.png)

#### App groups

**Add app groups** adds `App-{Name}-Required`, `-Available` and `-Uninstall` (Notepad++ becomes `NotepadPP`), or use **New app group** on one intent. They're created as Entra ID security groups when the app is published, or reused if a group has the name; the name is editable, and **Check names** shows which exist (with their number of users and devices). When no group has the exact name but one differs only in spaces, dashes or case (`App - 7-Zip - Required` for `App-7-Zip-Required`), the row offers **Use** that group instead of creating a near-duplicate. To match your own naming every time, change the pattern in *Settings > Intune > App groups*, for example `App - {Name} - {Intent}`. With app groups on for the tenant in *Settings > Intune > App groups*, they're added when the dialog opens; the pattern, words, description and an optional owner are set there too. A device in both Required and Uninstall keeps the app, so take it out of Required when you add it to Uninstall.

#### Permission to create groups

Creating groups needs `Group.ReadWrite.All`. With the account connection, AppPackager asks for it only when an app group is in the list, never in the connection setup: approve it in the browser, or, if your account can't, send an administrator the link the dialog gives (for that permission only). With the certificate connection, select **Approve as admin** and sign in once as a Global Administrator or Privileged Role Administrator: AppPackager adds the permission to its registration and grants it, then waits until Entra issues it (up to a minute). The certificate setup can grant it from the start with **Also allow creating app groups**. This permission can also change or delete any group in the tenant, so grant it only where app groups are used.

![With the certificate connection, an administrator approves once](screenshots/en/publish-admin-approval.png)

#### Advanced and validation

**Run in a PowerShell window**, or **Copy command** to run `Publish-ToIntune.ps1` yourself. The script works without AppPackager.

**Validate package** runs every check offline.

While the content uploads you see a percentage and an estimate. What lands in Intune: the app record and its icon, both command lines, the detection script, the architecture and minimum Windows requirements, the return codes, and the toast and restart settings. If anything fails or you cancel, the half-created app is deleted. When it's done, the result card links to **Open in Intune** and **Status in Intune**. [INTUNE-PUBLISH.md](INTUNE-PUBLISH.md) has the details and the script's parameters.

### Rolling out a new version gradually

![Apps with the same name: update, supersede or create](screenshots/en/publish-supersede.png)

Choosing **New app that supersedes** gives the new version an Intune app of its own, linked back to the previous one. It does nothing until assigned: assign it to a pilot group, then to the earlier app's groups. Those devices move to the new version; everyone else stays put, and the old app remains for a rollback.

- **Update** (the default): Intune installs the new version over the old one, and the package itself removes earlier versions as set on the existing copies step.
- **Uninstall first**: Intune runs the earlier app's uninstall command beforehand, even on devices where the earlier app isn't assigned.

Once no device runs the old version, unassign and delete it. Intune allows at most 10 apps in one supersedence chain.

### Watching the rollout

![Status in Intune](screenshots/en/status.png)

**Status in Intune** (on the result card, or **Status** in the package library) reads from Intune and changes nothing. It shows how many devices are installed, failed, pending, not installed or not applicable; the assignments and supersedence; and every device, problems first, with the error code and its usual meaning. For example `0x87D1041C` means the app wasn't detected after installing, so check the detection rule. Click an outcome to filter, or type in the search box. **Copy report** gives a table for a ticket and **Export CSV** saves an RFC 4180 file. A device appears after its next Intune check-in.

## Many apps at once

![The batch window](screenshots/en/batch.png)

Tick several apps in the catalog (or use **Add to batch**, or **Load kit**) and choose **Batch package**. One window sets what they share: company, owner, installation type, and what each package does with existing versions, including the clean reinstall and the reinstall-everywhere option described above.

### Publishing a batch

**Publish each package to Intune as soon as it's built** adds the same-name choice (update, supersede, create another, or skip) and the assignment, with the same group search, recent groups, pasted object IDs and excluded groups as the publish dialog. The tenant and assignment are confirmed before anything runs. The assignment goes only to apps the batch creates. An app the batch updates keeps its assignments as they are, and the batch adds none; to add assignments while updating, publish that app from the editor and choose Update.

### Running a batch

**Generate N packages** starts. While one package builds, the next installer downloads in the background, and each installer is checked against its SHA256. Every row shows its current stage with a real percentage (download, build, upload) and the time left. An `.exe` without known silent switches, or a name that matches several apps, is skipped with the reason; open it in the editor to finish by hand. **Save kit** writes the selection and options to `.vciobatch.json`, a failed publish can be retried on its own, and **Copy report** and **Export CSV** export the results.

## Microsoft 365 Apps

![The Microsoft 365 page](screenshots/en/m365.png)

The Microsoft 365 page builds Office as a Win32 app with Microsoft's Office Deployment Tool instead of PSAppDeployToolkit. Pick a package type on the left, set its options in the middle, and the right side shows the install XML, the uninstall XML and the detection script exactly as they will be written, with checks underneath.

### Apps suite

**Apps suite** is the main package. Choose the product to match the licence (Apps for enterprise for E3 and E5, Apps for business for Business Standard and Premium), Monthly Enterprise or Current Channel, 64 or 32-bit, and either a list of languages or the languages of Windows with a fallback. Tick the apps to leave out. By default the package also removes MSI versions of Office and the consumer Office that vendors preinstall, and detection treats a device that still has consumer Office as not installed. Shared computer activation is for Remote Desktop, Azure Virtual Desktop and shared devices. Office keeps itself updated from Microsoft's CDN on the chosen channel; if your tenant uses Cloud Update, that takes precedence.

### Add-ons and language packs

**Visio**, **Project** and **Language pack** are add-ons for devices that already have the suite. They install at the version, channel and languages Office already runs, so set the same channel and architecture as the suite. Uninstalling an add-on removes only that product.

### Building and publishing

**Import XML** reads an existing configuration, such as one from config.office.com, and lists anything it did not carry over (source paths, AppSettings, invalid app IDs).

**Build package** downloads the Office Deployment Tool from the Microsoft Download Center on first use, checks its Microsoft signature, and writes the package to the output folder as `M365-Base`, `M365-Visio`, `M365-Project` or `M365-Lang-<language>`. Each has a `Package` folder (`setup.exe` and the XMLs) and an `Intune` folder (the `.intunewin`, detection script and publish files). The tool is refreshed automatically when Microsoft publishes a new one.

**Publish to Intune** uses the same dialog as other apps. Assign the suite as Required to device groups and add it to the Enrollment Status Page's blocking apps; assign add-ons and language packs as Available. Microsoft 365 packages also appear in the package library, and **Reopen** brings them back to this page.

To try a package by hand, open an administrator command prompt in its `Package` folder and run `setup.exe /configure install-office.xml`. From a non-elevated prompt the UAC prompt starts setup in another folder, and it reports that it cannot find the configuration file.

## The package library

![The package library](screenshots/en/packages.png)

The Packages page lists everything in the output folder as a table, newest first, or by name, or with updates first, plus **Only with a new version**. Each row can be published straight to Intune without reopening the editor, checked with **Status** (for packages published from this computer), or reopened. A reopened package keeps every customization when you move to a new app version; only the installer and version change. The icon buttons open the Intune instructions, the folder in Explorer, or delete the package.

### In Intune

![Win32 apps of the tenant](screenshots/en/packages-intune.png)

**In Intune**, a page of its own in the top bar (Ctrl+5), names the tenant and lists every Win32 app in the tenant next to the application database, with apps that have a newer version first. It reads the tenant when you first open it; **Refresh** reads it again. Nothing in the tenant changes from this view until you publish.

#### Source column

The **Source** column says how each app was matched:

- **AppPackager**: published with this tool, recognised by the package mark in its notes or by a package on this computer that was published to it.
- **Same MSI**: made some other way, but its MSI product code is an installer of that application in the database.
- **Name match**: made some other way, with a name and publisher like a database entry. The installer itself could not be compared.
- **Updates itself**: Microsoft 365 Apps, which update from the Office CDN.
- **Not in database**: line-of-business apps and anything the database doesn't list.

#### Basic install or customised

For apps made outside AppPackager, **Packaging** says whether the app is a **basic install** (the vendor installer with ordinary silent switches, simple detection, no requirements, dependencies or extra return codes) or **customised**. Select a customised app to see what makes it so: an install script, a wrapper such as a PowerShell script or PSAppDeployToolkit, MSI transforms or properties, a configuration file, a detection script, requirement rules, dependencies or extra return codes. A package from AppPackager would not reproduce those.

Apps published with AppPackager that have a newer version get **Update to x.y**. With the package on this computer, the editor opens it at the new version with its customisations kept; build it and publish, and the publish step offers to update this app or to supersede it. Without the package here, a batch builds the new version from the database and publishes it as the batch settings say. **Status in Intune** and **Open in Intune** work for every row.

#### Taking over and superseding apps made elsewhere

An app made outside AppPackager that matches the database can be brought under AppPackager in one of two ways.

**Take over** is offered only for a basic install. AppPackager downloads that application from the database and opens it in the editor. Build it, then **Publish**: the publish dialog is already pointed at that Intune app and shows a comparison of what it has now and what it will have (name, version, install and uninstall commands, detection, return codes). Tick the confirmation to enable **Publish now**. The app keeps its id, assignments, icon and history; its content, commands, detection and return codes become those of the package, and its previous notes are kept under the notes of the package. From then on it shows as **AppPackager** and updates like any app published with it.

**Supersede** is offered for every matched app, and is the only choice for a customised one. The publish step creates a new app from the package that supersedes the old one, set to **Uninstall first** so Intune removes the old app before installing the new one where you assign it. Assign it to a pilot group first. The old app is not changed.

#### Assignments

**Edit**, at the top of the details of an app AppPackager published, opens its package in the editor when the package is on this computer. An app published from another computer can't be edited here yet.

**Assignments...**, in the details of any app in **In Intune** and in **Status in Intune**, lists the current assignments of the app and lets you remove them or add new ones with the same choices as publishing: required, available or uninstall; groups, all users or all devices; excluded groups. Nothing changes until **Save assignments**. Intune keeps exactly the list you save, and every assignment you keep is written back as it was, with its filter, deadline and notification settings. Before saving, AppPackager reads the assignments again: if someone changed them in Intune after you opened the window, nothing is saved and the window shows them as they are now. Apps with assignments from a policy set are changed in the policy set instead.

#### Changes made in Intune

![An app changed in Intune](screenshots/en/packages-intune-changed.png)

Every time AppPackager writes an app (publish, take over, assignments), it records what it set: the app's settings, its content version and its assignments. The record is kept on this computer, and a short line goes at the end of the app's notes, for example `VCIO state: 3f9a1c2b7e4d, 2026-12-04`. That line lets any computer running AppPackager tell whether the app was changed since. Leave it in the notes.

When **In Intune** reads the tenant, apps changed since AppPackager set them show **Changed in Intune** in the Source column, and the filter has a **Changed in Intune** entry. Select one to see each change, with what AppPackager set and what Intune has now. If the last change was made from another computer, this one can tell that the app changed but not what: open it in Intune to see. Changes are found when AppPackager reads the tenant, not as they happen.

**Keep Intune's changes**, in the details, accepts them as they are: nothing else changes in Intune, and the app is no longer flagged. Apps published before 1.4.0 have no record yet: **Start tracking** records them as they are now.

Before any update, takeover or assignment change, AppPackager reads the app again. If it was changed in Intune, it shows the changes first:

![Keep or overwrite changes made in Intune](screenshots/en/drift.png)

- **Keep Intune's changes**: the update goes ahead and keeps changes such as the name, description, owner, requirement rules and assignments. Commands, detection, return codes, version and content always come from the new package.
- **Overwrite...**: puts back what AppPackager set, including its assignments. You confirm it, and it is written to the drift history (`drift\<tenant>\history.log` in the AppPackager data folder) and the log.
- **Cancel**: nothing is written.

Overwrite needs the record of this computer, so it is offered only on the computer that set the app last. A batch has no one to ask: it keeps the changes made in Intune and says so on the item.

## Settings reference

Settings lists its sections down the left side.

### General

Interface language, new-version checks and **Check now**, install for my user, desktop shortcut, the packages folder, the data folder and **Logs**.

Keep the packages folder out of OneDrive and other synced folders. Every installer and `.intunewin` would upload, and a sync can change files after the build, which makes AppPackager build the package again before testing or publishing. AppPackager warns about it under the field.

![Settings, General](screenshots/en/settings.png)

### Appearance

Light, dark, or follow Windows. The moon and sun button in the top bar switches at any time.

### Company

The company name, logo, accent colour and dialog style new packages start with. Each package can change them on its [branding step](#branding-step).

![Company section](screenshots/en/company.png)

### Defaults

The starting values of every new package and of the batch: installation type, countdown, blocking, disk check, existing-version handling and what to do when removal fails, messages, preferred architecture and installer language. Changing them doesn't change packages you already made.

![Defaults section](screenshots/en/defaults.png)

### Microsoft Intune

The connection publishing uses (account or certificate), the tenant, the subscription check, certificate renewal and **Disconnect**. See [Connecting](#connecting).

![Settings, Microsoft Intune](screenshots/en/intune.png)

### App groups

Saved per tenant. **Offer app groups when publishing a new app** adds the groups to the publish dialog when it opens. The name pattern uses `{Name}` (the app name without spaces or punctuation: Notepad++ becomes NotepadPP) and `{Intent}` (the word of each group, editable). To reuse groups you already have, match their naming, for example `App - {Name} - {Intent}`; for an app with spaces in its name, **Check names** in the publish dialog offers your existing group instead. Description and an optional owner (a user object ID) are set here too. See [App groups](#app-groups).

### Components

The application database and its update address, how often it's checked, re-download and offline import (put `catalog.json.gz` and `catalog.json.gz.sig` from the *catalog* release in one folder, then import the `.gz`; the two names must stay exactly as published); PSAppDeployToolkit; IntuneWinAppUtil. The database is rebuilt every day from winget and signed by VirtualCaffeine, and AppPackager uses no database without that signature. The toolkit and IntuneWinAppUtil are checked against their publishers' signatures.

![Components section](screenshots/en/components.png)

### About

Version, executable signature, author and licenses. **Report a problem** and **Request an app** open the public issue forms with your AppPackager version and catalog date filled in, and **Buy me a coffee** is there if AppPackager saves you time. It stays free either way.

![About section](screenshots/en/about.png)

## Reporting a problem or requesting an app

Problems and requests go to the public issue forms of the releases repository on GitHub:

- **Report a problem with this app**, on the app's card in the catalog and under the build result in the editor, fills in the app, its winget ID, version and installer type, and your AppPackager version and catalog date.
- **Request an app** appears beside the results when a catalog search finds nothing, or nothing with curated data. One issue per app: add a thumbs-up to an existing request instead of a new one, since requests with the most votes are done first.
- **Report a problem** in *Settings > About* is for the app itself.

Issues are public and need a GitHub account. Clean logs of tenant, user and device names before you paste them. Security problems go privately, see `SECURITY.md`.

## Keeping AppPackager current

AppPackager checks for a new version at start (at most once a day) and every few hours while it's open, and posts a notice on Home. **Settings > General > Check now** checks immediately.

### What's new before updating

A new version shows what changed first: **See what's new** (on Home, or in *Settings > General*) opens the list of changes of every version between yours and the newest, read from the public `CHANGELOG.md` that each release carries. Nothing is downloaded yet.

![What's new in a new version](screenshots/en/whats-new.png)

- **Update now** downloads it, verifies it against the release's `SHA256SUMS.txt`, and restarts into it. Packages, settings, the database and tools are kept.
- **Later** closes the window; the notice stays on Home.
- **Skip this version** removes the notice for that version. Settings still offers it, and a newer version shows again.
- **Release page** opens the release on GitHub.

A copy in a folder it can't write (Program Files, a share) opens the release page to download instead.

The check reads the release files on github.com rather than the GitHub API, so the 60-requests-an-hour API limit shared by everyone behind one office IP doesn't block it. A release published in the last minute or two may not be visible yet; check again shortly.

### Update channels

AppPackager has three channels. Pick yours in **Settings > General > Update channel**.

- **Stable** (the default). The release everyone gets. Home and the update card only ever suggest Stable here.
- **Beta**. The next release a few days early, after it has passed every test the build runs. Your copy is offered betas and reads the beta catalog, where curated changes (name patterns, processes, notes) arrive two days before everyone else.
- **Nightly**. A build of the newest code, at most once a day and only when something changed. Same tests and signature as a release, but nobody has used it yet. Version numbers have four parts (for example 1.6.7.2). Nightlies are removed after 14 days.

**Check now** always lists the newest Stable, Beta and Nightly, whatever your channel, with the date and what changed.

![Available builds](screenshots/en/builds.png)

- **Update to x.y.z** on the Stable card installs the recommended release.
- **Install this build** on a Beta or Nightly card asks once, then installs it. A test build is for your own PC, not for customer work.
- **Go back to Stable x.y.z** shows on the Stable card when you run a beta or nightly. Your settings, tenant list and drift records are copied to a dated folder under `backups` in the data folder first. Sign-ins and certificates stay as they are. The channel goes back to Stable.

Every build installs the same way: the zip is checked against its `SHA256SUMS.txt`, the program must be signed by Virtual Caffeine IO LLC and name AppPackager, and the application restarts in it. You never download anything by hand. Without Go back to Stable, AppPackager never installs an older version.

A company catalog address of your own is never replaced by the beta catalog.

## Command line

```powershell
VCIOAppPackager.exe --build <project.json|installer> [--out <folder>] [--native]
VCIOAppPackager.exe --batch <id1,id2,...|@kit.vciobatch.json> [--tenant <name|domain|tenant ID>] [--mode Silent|Notify] [--company <name>] [--existing RemoveAll|KeepNewer|InstallOver] [--reinstall] [--expect <version>/<arch>/<scope>/<type>/<sha256>] [--out <folder>]
                     [--publish [--if-exists Update|Supersede|CreateNew|Fail [--supersedence Update|Replace]]
                                [--assign none|available|required] [--assign-to AllUsers|AllDevices|Group] [--group <names or ids>] [--exclude-group <names or ids>]]
VCIOAppPackager.exe --sandbox <package folder>
VCIOAppPackager.exe --setup | --update-catalog [--force] | --update [--check]
VCIOAppPackager.exe --install [--desktop-shortcut] [--quiet] | --uninstall [--purge] [--quiet]
VCIOAppPackager.exe --version | --help
```

`--batch` takes winget IDs and Microsoft Store product IDs. `--existing RemoveAll` removes any installed version; `--reinstall` reinstalls where the app is already present. `--expect` (one app only) packages exactly that installer or nothing: when the catalog's version, architecture, scope, installer type or SHA-256 differs, the run stops with exit code 2 and names the part. `--publish` uses this computer's connection, so the certificate connection is the one to use for scheduled runs. `--tenant` picks the tenant for this run by its name, domain or tenant ID (`--tenant Contoso`). It applies to that run only and is never saved, so a run that is stopped halfway, or two runs for two tenants at once, never leave the app in the wrong tenant. An unknown name stops the run and lists the tenants. `--if-exists Supersede` publishes each new version as a new app superseding the old one. `--group` and `--exclude-group` accept group names or object IDs, repeated or comma-separated. A name that matches no group, or more than one, stops the run before anything is built.

## When something goes wrong

Where to look first:

| Location | What's there |
| --- | --- |
| Settings > General > **Logs** (`...\AppPackager\logs\app-YYYYMMDD.log`) | Everything AppPackager did: downloads, builds, publishing, update checks, the environment at start. Kept 14 days. |
| `<package>\build.log` | That package's build. |
| The device: Intune Management Extension logs folder under `C:\ProgramData\Microsoft`, or `C:\Windows\Logs\Software` when the package doesn't log to Intune | `<App>_PSAppDeployToolkit_Install.log`, the MSI logs, and Intune's own `AppWorkload.log` |

Common problems, by where they show up:

**On devices**

| Problem | Fix |
| --- | --- |
| Error 0x8007EA61 (60001) | The package script failed; its log on the device says why. A failed removal reports 69001 and an uninstall that left the app behind reports 69002. *Status in Intune* explains each code. |
| Error 0x80070002 | The setup exited with code 2, which Intune shows as "file not found". If the package log exists on the device, the code came from the setup. If not, Intune never started the package (antivirus, incomplete content). A setup that hits a busy Windows Installer exits with 1618, and Intune retries in 5 minutes. |
| Intune reports *not detected* after installing | Check the program name with **Show matches on this PC** and **Test on this computer**. The detection output explains a missing package mark. |
| Intune says *installed* but nothing was reinstalled | An earlier package of the same app left its mark, and Intune skips devices that already have the required version. Turn on **Reinstall also where the app is already installed**, rebuild and publish. |
| Two apps of the same product in Intune | They install at the same moment, fight over Windows Installer, and one satisfies the other's detection. Update or supersede one of them, or assign only one. |

**Publishing**

| Problem | Fix |
| --- | --- |
| Intune refuses (401 or 403) | The connection window explains it: role not active in PIM, no Intune license or subscription, missing consent. The certificate connection avoids user roles entirely. |
| Group search says it needs a permission | The connection predates 1.1.0. Use the consent link in the dialog, or run the connection setup again in Settings. Object IDs work meanwhile. |
| "Constrained Language" during tests or publishing | App Control is limiting PowerShell on this machine. Signed releases of AppPackager run their scripts in full language mode. |

**Downloads and AppPackager itself**

| Problem | Fix |
| --- | --- |
| Windows won't start AppPackager | For SmartScreen choose *More info*, then *Run anyway*. For Smart App Control or an App Control policy, read [SIGNING.md](SIGNING.md). |
| Installer download fails (HTTP 404) or *Link unavailable* | The vendor moved the file away from the URL in winget. AppPackager offers the vendor's site; download the installer there and drop it on **New package**. The next database update picks a version with a working link if one exists. |
| SHA256 mismatch | The file at that URL changed after winget recorded it, and AppPackager won't use it. Get it from the vendor yourself and drop it on **New package**. |
| IntuneWinAppUtil failed | The built-in packager takes over automatically and makes the same `.intunewin`. Very long paths go straight to it; a shorter packages folder lets Microsoft's tool run. |
| Update check fails | Usually the network or a proxy. The message names the cause, and for a GitHub rate limit, when it resets. |
| *You have the latest version* right after a release | Wait a minute or two and press **Check now** again. |

For anything else, [open an issue](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/issues) and attach the application log with anything sensitive removed.

---

<p align="center">VCIO AppPackager · <a href="https://virtualcaffeine.io">VirtualCaffeine</a> · built on <a href="https://psappdeploytoolkit.com">PSAppDeployToolkit</a></p>
