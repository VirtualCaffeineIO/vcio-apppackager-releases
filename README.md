<p align="center"><img src="docs/assets/hero-en.svg" alt="VCIO AppPackager: from installer to Intune" width="100%"></p>

# VCIO AppPackager

Package Windows applications for Microsoft Intune without hand-writing install scripts. Pick an app from the winget or Microsoft Store catalog, or drop in your own MSI or EXE, and AppPackager builds a PSAppDeployToolkit 4 package, a detection script and the `.intunewin`, tests it locally or in Windows Sandbox, and publishes it to Intune, assigned to the groups you pick by name, with exclusions.

It also builds Microsoft 365 Apps (the suite, Visio, Project and language packs) as Win32 apps with the Office Deployment Tool.

AppPackager is free. It is built for IT consultants and small MSPs who run Intune for several small tenants, and for in-house admins of companies with 50 to 500 devices: people who know packaging but don't want to hand-write PSAppDeployToolkit scripts each time.

This repository holds the releases, the daily application database and the user documentation. The application downloads its updates and its database from here.

## What is tested

The catalog has about 16,600 apps from winget. About 175 of them carry curated data written by hand: the name the app registers, the processes to close, the uninstall switches and notes. Most of that data has not been tested on a real install yet; the catalog will say which apps were tested, with the version and the date, as testing goes on. Everything else comes straight from winget and is **not tested by us**. Test every package on a test device or in Windows Sandbox (both are built in) before you assign it widely.

Packages install over what is already on the device by default, and leave other products with a similar name alone. See [Existing copies step](docs/USER-GUIDE.md#existing-copies-step) in the guide.

## Report a problem or request an app

- [Problem with an app package](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/issues/new?template=app-problem.yml)
- [Request an app](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/issues/new?template=app-request.yml): one issue per app; add a thumbs-up to an existing request instead of a new one
- [Bug in AppPackager](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/issues/new?template=bug-report.yml)

The app has the same links on the catalog card, in the editor and in Settings > About, filled in with the app and the versions. Issues are public: clean logs before you paste them. Security problems go privately, see [SECURITY.md](SECURITY.md).

If AppPackager saves you time, you can [buy me a coffee](https://buymeacoffee.com/virtualcaffeineio). It stays free either way.

## Download

1. Download `VCIO-AppPackager-<version>-win-x64.zip` from the [latest release](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/releases/latest) and check it against `SHA256SUMS.txt`.
2. Extract it and run `VCIOAppPackager.exe`. Windows 10 or 11 x64. At first start it offers to install itself for your user (no administrator rights needed). Run it with `--portable` to keep everything next to the executable instead.

Releases are code-signed by Virtual Caffeine IO LLC. A newly issued signing certificate takes time to build SmartScreen reputation, so Windows may still warn on the first runs ([details](docs/SIGNING.md)).

## Documentation

- [User guide](docs/USER-GUIDE.md)
- [Publishing to Intune](docs/INTUNE-PUBLISH.md)
- [Security](SECURITY.md)

The `catalog` release is the application database, rebuilt every day from [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs). It is not a version of the application. `catalog-beta` is the same database with the newest curated data, for copies with *Get early versions* on.

New versions are published as a beta (pre-release) first and become the latest release after they have run on real tenants for a couple of days.

## Licence

Proprietary software of Virtual Caffeine IO LLC, free to use under the terms in [LICENSE](LICENSE). Generated packages contain PSAppDeployToolkit (LGPL-3.0), with its licence files. See [NOTICE.md](NOTICE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

<p align="center"><a href="https://virtualcaffeine.io"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vcio-logo-dark.png"><img src="docs/assets/vcio-logo.png" alt="VirtualCaffeine" width="260"></picture></a></p>
