# Agent guide

This repository maintains the Chocolatey package for Subsurface, not the
upstream application. Start from the repository root so your agent can find
this guide. For a package update, read
[the Subsurface package skill](.agents/skills/subsurface-choco/SKILL.md) first.
That file is the source of truth for the release workflow, even in clients
that do not discover `.agents/skills/` automatically.

## Repository layout

- `subsurface/subsurface.nuspec`: Chocolatey metadata, version, and file list.
- `subsurface/tools/`: Chocolatey install and uninstall scripts.
- `subsurface/update.ps1`: AU updater; run it from `subsurface/`.
- `prek.toml`: offline repository checks using prek's built-in hooks.

## Local checks

Install [prek](https://prek.j178.dev/installation/) 0.6.1 or newer. From the
repository root, run `prek install` to enable both Git hooks, then run
`prek run --all-files` before handing off changes. Use
`prek validate-config prek.toml` to validate hook configuration changes.
These checks do not download or run the Subsurface installer.

The `commit-msg` hook requires a Conventional Commit subject:
`type(scope)!: description`. Both the scope and `!` are optional. For example:
`fix(subsurface): correct the installer checksum`. Allowed types are `build`,
`chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`,
and `test`.

On Windows with Chocolatey, run `choco pack subsurface/subsurface.nuspec`
from the root to validate package changes. Verify that the upstream installer
URL, nuspec version, and SHA-256 of the installer agree. Keep installer
binaries and built `.nupkg` files out of Git.

## Review and release

- Keep changes focused and preserve unrelated working-tree edits.
- Report the checks actually run and flag any skipped verification.
- Test installs, upgrades, and uninstalls in a disposable Windows environment
  only with approval; they change system state.
- Present changes for maintainer review before pushing to GitHub. Chocolatey
  publication requires separate explicit approval. Never commit credentials.
