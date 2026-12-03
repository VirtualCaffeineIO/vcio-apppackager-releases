# Third-party notices

VCIO AppPackager is proprietary software of Virtual Caffeine IO LLC, licensed under the terms in [LICENSE](LICENSE). It includes or uses the components below, each under its own licence.

## PSAppDeployToolkit

- Project: https://github.com/PSAppDeployToolkit/PSAppDeployToolkit - https://psappdeploytoolkit.com
- Licence: GNU Lesser General Public License v3.0 (LGPL-3.0)
- Use: this project is **based on** PSAppDeployToolkit. The official v4 template is **downloaded at run time** from the project's GitHub releases, its digital signature is checked, and it is copied, with no change to the module, into each generated package. VCIO AppPackager only generates `Invoke-AppDeployToolkit.ps1` and customises the configuration, text and image files the toolkit provides for that purpose. The PSAppDeployToolkit source code is available at the link above.

## Microsoft Win32 Content Prep Tool (IntuneWinAppUtil.exe)

- Project: https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool
- Licence: Microsoft Software License Terms (see the repository)
- Use: **downloaded at run time** from Microsoft's official repository and used only after its Microsoft digital signature is verified. It is **not redistributed** by this project. When it is unavailable, VCIO AppPackager uses its own packager, compatible with the `.intunewin` format.

## Windows Package Manager Community Repository (winget-pkgs)

- Project: https://github.com/microsoft/winget-pkgs
- Licence: MIT
- Use: the application database (`catalog.json.gz`) is derived from the public manifests of this repository (name, publisher, version, official URLs, SHA256, silent switches, product codes, *Installed apps* entries and package dependencies).

## Microsoft Store catalog

- Service: the public catalog of the Microsoft Store (`storeedgefd.dsx.mp.microsoft.com`, `displaycatalog.mp.microsoft.com`)
- Use: only when the user searches the Store or publishes a Store app, to read the product id, name, publisher, description and logo. Store apps are **published by reference**: Intune installs and updates them from the Store, and nothing of the Store is downloaded into a package or redistributed.

## YamlDotNet

- Project: https://github.com/aaubry/YamlDotNet
- Licence: MIT
- Use: reading the YAML manifests in the database generator (`tools/CatalogBuilder`). Not part of the application executable.

## .NET and test libraries

- .NET runtime and WPF (https://github.com/dotnet) - MIT - included in the self-contained executable.
- xUnit (https://github.com/xunit/xunit) - Apache-2.0 - used by the tests only.

## Application code under the MIT License

Portions of the VCIO AppPackager source code are used under the following licence.

```
Copyright (c) 2026 Sérgio Sant'Ana Junior - Jornada 365 (https://jornada365.cloud)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Trademarks

Microsoft, Windows, Intune and Microsoft 365 are trademarks of Microsoft Corporation. The names and logos of the applications listed in the catalog belong to their respective owners. This project is not affiliated with Microsoft or with the PSAppDeployToolkit project.

VirtualCaffeine is a name of Virtual Caffeine IO LLC.
