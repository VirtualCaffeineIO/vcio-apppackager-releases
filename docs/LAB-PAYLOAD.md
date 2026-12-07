# Lab payload

How AppPackager hands a package to the shared test lab, where it is installed, detected and uninstalled on a clean virtual machine. The lab side of the contract is `docs/APPPACKAGER-PAYLOAD-HANDOFF.md` in app-knowledge.

## Export

```powershell
VCIOAppPackager.exe --export-lab-payload <package folder> --out <new folder>
    [--installer-sha256 <sha256>] [--recipe <app-knowledge ref> --recipe-sha256 <sha256>]
```

`--installer-sha256` refuses the export unless the installer in the package has exactly that hash. `--recipe` and `--recipe-sha256` record the approved shared recipe the package follows; AppPackager records them as given and the lab checks them.

The export folder holds:

```text
Package/                   the package exactly as built (every file, hidden ones too)
Intune/Detection_<name>.ps1  the generated detection script
files-manifest.json        every file: path, bytes, SHA-256
handoff.json               the build, the app, the commands, return codes, detection and package mark
```

Not exported: the `.intunewin`, `intune-app.json`, the publish and Sandbox scripts, the icon, `project.json` and `package-manifest.json`. The package folder is not changed.

Exit codes: 0 exported, 2 wrong usage, 3 refused. A package is refused when:

- its `package-manifest.json` does not verify for this Windows user (built by someone else, on another computer, or changed since);
- `project.json` or `intune-app.json` no longer match the build;
- it is not Silent, or it installs for the user (the lab runs it as SYSTEM with nobody signed in);
- `Package/` holds a link, a reserved name (`CON`, `NUL`, `COM1`), a name ending in a dot or space, two paths that differ only in case, or more than 20,000 files or 30 GB;
- the export folder is not empty, or is inside the package (or the other way round).

## files-manifest.json

Schema `app-lab-files/1`. UTF-8 without BOM, LF line endings, one final newline. Paths are relative to the export root with forward slashes and sorted ordinally (capitals first). Hashes are lowercase SHA-256.

```json
{
  "schema": "app-lab-files/1",
  "payload_root": "Package",
  "file_count": 412,
  "total_bytes": 3456789,
  "files": [ { "path": "Package/Files/7z2606-x64.msi", "bytes": 1966080, "sha256": "..." } ],
  "empty_directories": [ "Package/SupportFiles" ],
  "detection": { "path": "Intune/Detection_7-Zip_26.06.ps1", "bytes": 6123, "sha256": "...", "role": "detection" }
}
```

`handoff.json` names the SHA-256 of these exact bytes (`payload_manifest.sha256`). Check that first, then every file.

## handoff.json

Draft `app-lab-payload/1`. The main parts:

| Field | What it says |
|---|---|
| `request_id` | `apppackager-<run id>-<attempt>-<app>` in Actions |
| `producer` | AppPackager version that built and exported it, commit, `PackageRevision` fingerprint, toolkit version, the Actions run |
| `recipe` | the approved app-recipe/1 file (ref and SHA-256), or null |
| `app` | catalog id, version, architecture, scope `machine`, installer path, type, bytes and SHA-256 |
| `commands` | install and uninstall verbatim from `intune-app.json`, split into arguments, working folder `Package`, SYSTEM, timeout |
| `return_codes` | Intune's defaults (0, 1707, 3010, 1641, 1618) plus the package's extra success codes |
| `detection` | the script, 64-bit PowerShell as SYSTEM; detected = exit 0 with output, not detected = exit 1, anything else recorded as it is |
| `mark` | `HKLM\SOFTWARE\VirtualCaffeine\AppPackager\Apps\<id>` (64-bit view), written at the end of install and repair, removed by uninstall; `binding` says what ties it to the package and what does not |
| `constraints` | minimum Windows, architecture, restart behavior, processes closed, whether earlier copies are removed |

## The Lab payload workflow

*Actions > Lab payload > Run workflow* (main only, never scheduled) takes the app id and, optionally, the expected installer SHA-256 and the recipe. It builds that catalog app with the mode Silent (`7zip.7zip` by default), exports it, checks every file against `files-manifest.json`, uploads the export as the artifact `lab-payload-<app>` (kept 3 days, hidden files included), then installs, detects and uninstalls a copy on the runner. The run summary lists the run id, artifact id, the digest of the zip and the manifest hash. Give the lab the run id; it downloads the artifact with a read-only token and checks every file again before anything runs.
