<p align="center"><img src="docs/assets/hero-en.svg" alt="VCIO AppPackager: from installer to Intune" width="100%"></p>

# VCIO AppPackager

Package Windows applications for Microsoft Intune without hand-writing install scripts. Pick an app from the winget or Microsoft Store catalog, or drop in your own MSI or EXE, and AppPackager builds a PSAppDeployToolkit 4 package, a detection script and the `.intunewin`, tests it locally or in Windows Sandbox, and publishes it to Intune, assigned to the groups you pick by name, with exclusions.

It also builds Microsoft 365 Apps (the suite, Visio, Project and language packs) as Win32 apps with the Office Deployment Tool.

This repository holds the releases, the daily application database and the user documentation. The application downloads its updates and its database from here.

## Download

1. Download `VCIO-AppPackager-<version>-win-x64.zip` from the [latest release](https://github.com/VirtualCaffeineIO/vcio-apppackager-releases/releases/latest) and check it against `SHA256SUMS.txt`.
2. Extract it and run `VCIOAppPackager.exe`. Windows 10 or 11 x64. At first start it offers to install itself for your user (no administrator rights needed). Run it with `--portable` to keep everything next to the executable instead.

Coming from 1.1.0 or earlier: the executable was renamed in 1.2.0, so download 1.2.0 once and install it by hand; updates work in the app again after that.

Releases are code-signed by Virtual Caffeine IO LLC. A newly issued signing certificate takes time to build SmartScreen reputation, so Windows may still warn on the first runs ([details](docs/SIGNING.md)).

## Documentation

- [User guide](docs/USER-GUIDE.md)
- [Publishing to Intune](docs/INTUNE-PUBLISH.md)
- [Security](SECURITY.md)

The `catalog` release is the application database, rebuilt every day from [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs). It is not a version of the application.

## Licence

Proprietary software of Virtual Caffeine IO LLC, free to use under the terms in [LICENSE](LICENSE). Generated packages contain PSAppDeployToolkit (LGPL-3.0), with its licence files. See [NOTICE.md](NOTICE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

<p align="center"><a href="https://virtualcaffeine.io"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/vcio-logo-dark.png"><img src="docs/assets/vcio-logo.png" alt="VirtualCaffeine" width="260"></picture></a></p>
