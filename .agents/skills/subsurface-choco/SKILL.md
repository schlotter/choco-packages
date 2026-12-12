---
name: subsurface-choco
description: Use when updating the Subsurface Chocolatey package. Verify and pack.
license: Unlicense
---

# Update the Subsurface Chocolatey package

Paths below are relative to the repository root. Start by reading `AGENTS.md`
and checking `git status --short`. The package workflow requires Windows,
PowerShell, Chocolatey CLI, and the `au` PowerShell module. The repository
checks in prek do not require those packaging tools.

## Update

1. From the repository root, run in PowerShell:

   ```powershell
   Set-Location subsurface
   .\update.ps1
   ```

   The updater selects the highest version of the Windows release installer
   linked from <https://subsurface-divelog.org/downloads/>, downloads it via
   AU, and updates the nuspec and the install script. AU can purge previous
   downloads from `tools/`; do not store anything irreplaceable there.

2. Inspect the diff even if AU reports success. The `<version>` in
   `subsurface.nuspec` must match the version in `$url` in
   `tools/chocolateyinstall.ps1`. Expect the upstream `Subsurface-<version>-CICD-release-installer.exe`,
   `fileType = 'exe'`, a 64-digit hexadecimal checksum, and
   `checksumType = 'sha256'`. Do not change the uninstall script for a
   version-only bump unless the upstream uninstall behavior changed.

3. Verify the checksum against the actual EXE from the exact upstream HTTPS
   URL in the install script. Use `Get-FileHash -Algorithm SHA256 -LiteralPath`
   with the downloaded file's path. Hash the installer, not a ZIP or `.nupkg`.
   The installer is downloaded at install time; the nuspec packages the
   PowerShell scripts, not the installer.

## Recover from a partial AU update

If AU fails or leaves a blank checksum or stale version, do not build or
publish that state. Check the upstream installer URL and download the file
again if its provenance is uncertain. If PowerShell cannot run `Get-FileHash`,
use a working PowerShell session or `sha256sum` where available. Reconcile the
nuspec version, installer URL, checksum, and checksum type, then verify the
whole diff. Do not disable checksum validation to get a build through.

## Validate and hand off

From the repository root:

```powershell
prek run --all-files
choco pack subsurface/subsurface.nuspec
```

Do not commit downloaded installers or generated packages. If approved, test
from the package output directory in a disposable Windows VM using
`choco install subsurface --source . --version <version>` for a fresh install.
Use `choco upgrade subsurface --source . --version <version>` for an upgrade
from an older version. Replace `<version>` with the exact nuspec version.
Report what was actually tested, including any checks that were skipped.

Present the diff, upstream URL, verified checksum, and build result for review.
Do not push to GitHub before the maintainer approves. Only after separate
approval to publish, push the reviewed `.nupkg` from its output directory to
`https://push.chocolatey.org/` with `choco push`. Use configured credentials;
never place an API key in a file, command line, or review output.
