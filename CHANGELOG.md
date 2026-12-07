# Changelog

## 1.6.13

- **Reads lab evidence.** The app now understands approved lab results for one exact installer (catalog id, version, architecture, scope, SHA-256 and installer type). It expires them on time and drops them when later evidence fails. Nothing shows it yet and the catalog carries none: the badge "Installer verified in the lab" comes in a later beta, once the first results are approved.

## 1.6.12

- **Exact key for detection and removal.** The catalog can now name the exact key an app registers under Installed apps (WinMerge registers `WinMerge_is1`). A package of such an app detects, removes and keeps only the entry with that key, on top of its name. Another program with a similar name is left alone. WinMerge is the first app with one. Projects without a key build exactly as before.

## 1.6.11

- **Export for the test lab.** `--export-lab-payload <package folder> --out <folder>` copies a Silent package built on this computer for the shared test lab, with a list of every file and its SHA-256 (`files-manifest.json`) and a description of the build, the commands, the return codes and the detection (`handoff.json`). A package changed after its build, built by someone else, that notifies, or that installs for the user is refused. Nothing in the package changes.

## 1.6.10

- **What changed, as written.** Words in *italics* in the update window and the list of builds no longer show their asterisks.
- **Shorter build cards.** Check now shows only what changed in each build, without the download notes every release repeats.

## 1.6.9

Verified, part 2.

- **How far an app was checked.** Every catalog app and the installer step of the editor carry a badge: **Verified 26.00 on** a date (a version passed a test and the result was approved by hand), **Tested, out of date** (older than six months or two major versions), **Curated, not tested**, or **From winget, not tested by us**. Hover over it for where and by whom it was tested.
- **Share the result.** A passing Windows Sandbox install now records the name the app registered, its publisher and the programs in its folder. *Share the result* shows them, saves them in the `curation-proposals` folder and can open a public issue filled in with them. Nothing in the catalog changes until it has been reviewed and approved.

## 1.6.8

Verified, part 1: fixes from the full review.

- **Catalog updates again.** Releases of the public repository are now immutable, so each catalog build is a release of its own and a small file names the current one. Copies before 1.6.8 keep the catalog of 6 Dec 2026 until they update.
- **Withdrawn curated data is gone at once.** A catalog built with the curated data now decides alone: an entry or a field removed there no longer comes back from the copy inside the app until you update.
- **Only tested toolkit versions.** AppPackager installs only the PSAppDeployToolkit versions it has pinned (4.1.5 to 4.1.8). A newer toolkit comes with an AppPackager update that has tested it.
- **Exact toolkit signer.** Every toolkit file must be signed by Patch My PC, LLC, compared exactly, not by part of a name.
- **New groups and assignments.** When a publish creates app groups, AppPackager waits and tries the assignments again (5 to 40 seconds) if Intune does not see the new groups yet.
- **Real packages in the build.** A new workflow builds 7-Zip and Notepad++ with the real toolkit and installs, detects and uninstalls them on a clean Windows runner.

## 1.6.7

Release channels.

- **Stable, Beta and Nightly.** *Settings > General > Update channel* replaces *Get early versions*: on becomes Beta. Stable is the default and the only one Home suggests to everyone. Beta gets the next release a few days early. Nightly gets a signed build of the newest code each day it changes, with a four-part version (1.6.7.1). Beta and Nightly read the beta catalog.
- **Check now lists all three.** The newest Stable, Beta and Nightly with date and what changed. Stable is recommended; a test build installs with *Install this build* after one question. Every build is checked the same way (hash, signature, product) and nobody downloads anything by hand.
- **Go back to Stable.** From a beta or nightly, one button goes back. Settings, the tenant list and drift records are copied to a dated backup folder first; sign-ins and certificates stay.

## 1.6.6

Safety. No new features: packages remove less, and releases reach a few people first.

- **Install over by default.** New packages no longer uninstall what is on the device before installing; the installer runs over it, which is how most setups upgrade and keeps data, settings and enrollment. Removing first is still there, and the build asks you to confirm it. **1.6.6 turns the company default to Install over once**: if you want removal back, set it again in *Settings > Defaults*.
- **Protected apps.** Databases, VPN clients, remote access tools, agents and shared runtimes that the catalog protects can't be removed first at all.
- **Other products are left alone.** A package no longer uninstalls, keeps or detects another product whose name looks the same (VS Code Insiders for VS Code, Firefox ESR for Firefox, 7-Zip ZS for 7-Zip, Zoom Rooms for Zoom). Each package carries a **Leave alone** list and the **publisher** of the app; catalog apps fill both in. A newer version of another product no longer makes a package report success without installing.
- **What happens, in one sentence.** The Existing copies step starts with what the package will remove, keep and install on each device. The warning about names that match other apps stands out more and is repeated when you build.
- **Curated data checked before it ships.** 175 curated apps were checked against the catalog: broad names were narrowed, and programs other software shares (python, java, node, dotnet, firefox for Tor Browser, mysqld) are no longer closed. Notes say when a switch accepts a license for you (Adobe Reader) or when an app needs a paid license (Oracle Java and other commercial apps). The catalog build now fails instead of publishing data that breaks these rules.
- **Beta first.** New versions are published as a beta and reach everyone a couple of days later; curated catalog changes too. *Settings > General > Get early versions (beta)* gets them first.
- **Tenants.** A publish in its own PowerShell window writes nothing more if you switch tenant meanwhile. `--tenant` on the command line is never saved, even when the run is stopped.
- **First publish.** The publish dialog says once that devices which already have the app reinstall it, and why.
- **Report a problem, request an app.** Links on the catalog card, in the editor and in *Settings > About* open the public issue forms, filled in. And a **Buy me a coffee** link, never more than that.
- The publish script in its own window now confirms with Y only.

Rebuild packages of these apps to get the safer names, processes and notes: 7-Zip, 1Password, Bitwarden, Blender, Brave, CPU-Z, CrystalDiskInfo, DBeaver, Discord, Dropbox, Everything, Figma, Firefox, Git, GIMP, Google Cloud SDK, HandBrake, IrfanView, Java (Temurin and Oracle), Krita, LibreOffice, MariaDB, MongoDB Compass, Nextcloud, Node.js, Notion, Obsidian, Postman, Power BI Desktop, PowerToys, PuTTY, Python, Remote Desktop Manager, Slack, SQL Server Management Studio, Sublime Text, Tailscale, Telegram, Thunderbird, Tor Browser, VirtualBox, Visual Studio Code, Webex, Zoom, .NET SDK. Packages already in Intune keep the script they were built with.

## 1.6.5

Tenants.

- **Several tenants.** Add tenant (top bar or Settings) connects another tenant; each keeps its own connection, certificate, App groups settings, saved groups and colour. Switching signs nobody out.
- **Always know where publishing goes.** The top bar shows the tenant in use by name and colour on every page; the publish dialog, the batch confirmation and In Intune name it too. A package last published to another tenant asks before it goes to this one.
- **Settings > Tenants** shows each tenant's connection and status (signed in, sign-in needed, certificate end date or expiry) with Switch, Rename, Remove and its colour.
- **Command line:** `--tenant <name, domain or tenant ID>` publishes a batch to that tenant and puts the one in use back afterwards.
- A computer connected before 1.6.5 keeps its connection as its first tenant.

## 1.6.4

See what's new before updating.

- **What's new first.** When a new version is out, **See what's new** (on Home or in Settings) lists what changed in every version since yours, read from the public changelog. Nothing downloads until you choose **Update now**.
- **Later** or **Skip this version.** Skipping hides the notice for that version; a newer one shows again.
- Every release now carries its `CHANGELOG.md`, and publishing a release fails when the changelog doesn't list its version.

## 1.6.3

Help where you need it.

- **Help bubbles on every screen.** A **?** beside the fields of every editor step, the catalog, Home, the package library, In Intune, the batch window, Settings, the connection window and the Microsoft 365 page. Each says what the field does, the safe choice and what goes wrong when it's wrong, and links to its own section of the user guide.
- **A complete user guide.** Every editor step and field, every part of the publish dialog and every Settings section has its own heading, with current screenshots, including the assignments editor, updating an app, approving app groups as an administrator and the help bubbles.
- A test fails the build when a bubble has no text, no section in the guide, or a heading it points to is renamed, and when a picture the guide shows is missing.

## 1.6.2

Clearer publishing.

- **Update keeps your choices.** Choosing Update in the publish dialog shows the app's assignments, marked *in Intune now*. What you add goes on top of them when you publish, and Remove takes one off. Before, the dialog's assignments were skipped on an update.
- **Clear outcome.** The card after publishing names the app that was updated (its version before and the date it was created) and lists the assignments added or removed. A new app without assignments says so.
- **Second app with the same name.** Creating it asks first, in plain words.
- **Near-twin groups.** Check names spots a group that differs only in spaces, dashes or case (`App - 7-Zip - Required` for `App-7-Zip-Required`) and offers to use it.
- **Help bubbles.** A **?** next to the confusing labels of the publish dialog, App groups settings and the certificate setup explains them, with a link to the guide.

## 1.6.1

- Certificate connection: when app groups need `Group.ReadWrite.All`, **Approve as admin** in the publish dialog adds and grants it with one administrator sign-in. No steps in Entra.
- **Check again** picks up a permission added in Entra right away. Before, it could take up to an hour, until the saved token expired.
- The certificate setup has a box, unticked by default, to grant `Group.ReadWrite.All` right away for app groups.
- Running the setup again keeps a registration that has `Group.ReadWrite.All`.

## 1.6.0

Assignments in the publish dialog.

- **Assignments** sit right under "If an app with this name already exists". For each intent (Required, Available, Uninstall) add any mix of All users, All devices, groups found by search, new app groups and excluded groups.
- **Add app groups** adds the three app groups in one click; **New app group** adds one to a single intent. They're created or reused when the app is published.
- What Intune refuses (a target on two intents, a group included and excluded) is caught before publishing. A warning shows when users and devices are both targeted with excluded groups.
- Certificate connection: the dialog checks that the registration has the application permission `Group.ReadWrite.All` before publishing app groups, and links the API permissions page when it doesn't.

## 1.5.0

In Intune and app groups.

- **In Intune** is a page of its own in the top bar (Ctrl+5), with the tenant name. The actions of an app are at the top of its details, with **Edit** to reopen its package when it's on this computer.
- **App groups**: publishing a new app can create one security group per intent (`App-{Name}-Required`, `-Available`, `-Uninstall`), editable before publishing and reused when they exist, and assigns each with its intent. Mixed user and device groups get a warning. Settings per tenant in *Settings > Intune*. Needs `Group.ReadWrite.All`, asked for only when you use app groups (approve in the browser, or an admin approves it once with the link the dialog gives). Connect to Intune never asks for it.
- After an update, Home shows once what version you're on, with a link to what's new. *Settings > About* has the link too.

## 1.4.2

Supply chain.

- The application database is signed every day with VirtualCaffeine's key, kept in Azure Key Vault where it can't be copied out. AppPackager reads no database without that signature, whether downloaded, imported or already saved on this computer. The first start after updating downloads the database again. For an offline import, keep `catalog.json.gz.sig` in the same folder as `catalog.json.gz`.
- IntuneWinAppUtil is version 1.8.7 exactly, as Microsoft published it: the file must match its SHA-256 as well as Microsoft's signature. Another saved copy is downloaded again.
- Releases: tests run without any secret, and signing and publishing run in separate jobs that only `main` can reach. Workflow actions are pinned to commits, the signing module to a version and NuGet packages to lock files. A release is never signed after publishing any more.

## 1.4.1

Security and fixes.

- Connecting to Intune: setup uses an existing registration again only when it's the one saved on this computer, or one an earlier setup made that you confirm after seeing its owners and certificates. A registration with a client secret, web redirects, another tool's certificate or other permissions is never used. The registration no longer allows device-code sign-in (run setup once to apply it; no new consent is needed). The consent link names the two permissions. Renewing or disconnecting a certificate removes its key from the registration.
- Sign-in only accepts the browser answer of its own request, and `VCIO_LOGIN_URL` / `VCIO_GRAPH_URL` accept Microsoft cloud hosts over https only. `Publish-ToIntune.ps1 -DeviceCode` is gone.
- Packages: a test or publication only starts when the package folder holds exactly what your build wrote. Copied or edited packages are built again.
- PSAppDeployToolkit: the template zip of a known release must be the published file, every program, library and module file must be signed, and the installed copy is checked file by file before each build.
- Application database: installers need an https link and a full SHA256, an older database never replaces a newer one, and AppPackager remembers who signs each app's installers. A later version that's unsigned or signed by someone else needs your OK in the editor, and a batch builds it without publishing it. Risky switches (network paths, addresses, transforms, patches) are flagged.
- Updates install only when signed by Virtual Caffeine IO LLC with the product name VCIO AppPackager. Only text files beside the executable are refreshed.
- Portable mode needs `--portable` once per copy; a data folder that came with a download is ignored.
- Exports to CSV and the clipboard can no longer start a formula in Excel.
- Fixes: a takeover can't be published without its confirmation; *Supersede* with no earlier version stops instead of updating; the drift fingerprint is written to Intune before it's saved here; saving assignments no longer takes in property changes nobody kept; a publication finished while another package is open still records its baseline; *Keep* without the detail keeps only what the package never sets; a batch whose drift check fails twice isn't published; requirement rules in Intune's combined list are read correctly.
- The daily database build downloads winget-pkgs as an authenticated client, retries refusals, and opens an issue when it fails.

## 1.4.0

Drift tracking.

- AppPackager records what it set on every app it writes (settings, content version, assignments), on this computer and as a `VCIO state` line in the app's notes, so any computer can tell when the app was changed in Intune since.
- **In Intune** flags apps changed since AppPackager set them, lists each change (what AppPackager set, what Intune has now), and adds a **Changed in Intune** filter. **Keep Intune's changes** accepts them; **Start tracking** records apps published before 1.4.0.
- Every update, takeover and assignment change reads the app again first. If it was changed in Intune: keep those changes, overwrite them (confirmed and logged in the drift history), or cancel. A batch keeps them and says so.

## 1.3.5

- **Take over** a basic app made outside AppPackager: the package of that application is published into the existing Intune app after a comparison of what changes and an explicit confirmation. Assignments, icon and history stay; the app's previous notes are kept.
- **Supersede** an app made elsewhere (the only choice for a customised one): a new app that uninstalls it first, for a pilot group, leaving the old app unchanged.
- **Assignments...**: view, add and remove the assignments of any app in Intune. Kept assignments are written back unchanged (filters, deadlines, notifications), and saving stops if someone changed them in Intune meanwhile.
- Hand-made MSI apps are also matched by their upgrade code, so an older version still finds its application in the database.

## 1.3.0

- **In Intune**, a new view on the Packages page: every Win32 app of the tenant next to the application database, with newer versions first. Each app shows how it was matched (published with AppPackager, same MSI as a database installer, name match, updates itself, or not in the database).
- Apps made outside AppPackager are classified as a basic vendor install or customised, with the reasons listed: install scripts, wrappers, MSI transforms or properties, configuration files, detection scripts, requirement rules, dependencies, extra return codes.
- Apps published with AppPackager that have a newer version can be updated from the view: through the package on this computer (customisations kept), or a batch build from the database when the package is elsewhere.

## 1.2.2

- A downloaded copy opened while the installed one is running now opens on its own instead of switching to the installed window, so it can offer the update.
- An install of 1.1.0 or earlier (`VCIO.AppPackager.exe`) is recognised: the downloaded copy offers to update it, closes it first when it is open, and replaces it.

## 1.2.1

- The minimize, maximize and close buttons stay on screen when the app opens maximized, at any display scale.
- A downloaded copy now offers to install itself, to update the installed copy when it is newer, or to open the installed copy. Run without installing, it uses the same settings and Intune connection as the installed copy instead of starting empty. Portable mode is chosen with `--portable` (folders that already run portable stay portable).

## 1.2.0

Microsoft 365 Apps.

- New Microsoft 365 page: build Microsoft 365 Apps as a Win32 app with the Office Deployment Tool. Four package types: the Apps suite, Visio, Project and language packs.
- The suite takes the product (enterprise or business), Monthly Enterprise or Current Channel, 64 or 32-bit, languages or the languages of Windows, apps to leave out, removal of MSI Office and of consumer Office preinstalled by the vendor, and shared computer activation.
- Visio, Project and language packs install at the version, channel and languages of the installed suite, and their uninstall removes only themselves.
- The install XML, uninstall XML and detection script are shown as they are edited, with checks for values the Office Deployment Tool rejects. Existing configurations (from config.office.com, for example) can be imported, with a list of what was not carried over.
- The Office Deployment Tool is downloaded from the Microsoft Download Center, used only with a valid Microsoft signature, and refreshed when Microsoft publishes a new one.
- Microsoft 365 packages appear in the package library and publish with the same dialog as other apps.
- The executable is now `VCIOAppPackager.exe`. Check for updates in 1.1.0 and earlier cannot install this version: download it once from the releases page and run it (or `--install` over the installed copy, which removes the old `VCIO.AppPackager.exe`). Updates work again from this version on.

## 1.1.0

Groups in the publication, and a new look.

- Search Entra ID groups by name in the publish dialog and the batch window: type part of a name, pick from the results (name, description, assigned or dynamic), pick a group used before, or paste an object ID.
- Assign to several groups at once, and exclude groups. Exclusions work with a group, all users or all devices, and use the same intent as the assignment. `Publish-ToIntune.ps1` takes `-GroupId id1,id2` and `-ExcludeGroupId`.
- `--group` and the new `--exclude-group` on the command line accept names as well as object IDs, repeated or separated by commas. A name that matches no group, or several, stops before anything runs.
- Assignment views show group names instead of object IDs where the permission allows.
- New interface: graphite and blue, a top bar with the page tabs, search and Intune state, and tables for the catalog and the package library.
- New permission: delegated `Group.ReadBasic.All` (and the same application permission in certificate mode), added by the connection setup and both Cloud Shell scripts. Connections set up with 1.0.0 keep working; the group search asks for a one-time admin consent and falls back to object IDs until it is granted.

## 1.0.0

First release.

- Package Win32 apps for Intune from the winget catalog, the Microsoft Store, or your own MSI or EXE, as PSAppDeployToolkit 4 packages with detection scripts and the `.intunewin`.
- Test on the local machine or in Windows Sandbox, publish to Intune with an account or an app certificate, follow install status, and package many apps in one batch.
- The Entra app registration created in each tenant is named `VCIO AppPackager`. Generated packages write their mark under `HKLM\SOFTWARE\VirtualCaffeine\AppPackager\Apps`.
- User data lives in `%LOCALAPPDATA%\VirtualCaffeine\AppPackager`, or `AppPackager-Data` next to the executable in portable mode. Environment variables use the `VCIO_` prefix.
- Releases, the daily application database and the public documentation are in `VirtualCaffeineIO/vcio-apppackager-releases`. Updates are accepted only when signed by Virtual Caffeine IO LLC.
- Proprietary licence (see `LICENSE`), free to use.
