# Ploy installers

This repository holds only the official installers of Ploy, by Bruno Ramos (Brunescco). It contains no source code.
Ploy's site is https://ploy.brunescco.com.

## Downloads

Each version is a release tagged `v<version>`, for example `v2.0.1`. The latest one is at
https://github.com/realbrunoramos/ploy-releases/releases/latest.

| System | File | Notes |
| --- | --- | --- |
| Windows 10 and 11, x64 | `Ploy-<version>-Setup.exe` | Installs for the current user, without administrator rights |
| macOS 15 or later, Apple Silicon | `Ploy-<version>.dmg` | Drag Ploy to Applications |

Every file has a `.sha256` beside it. To check a download:

- **Windows (PowerShell):** `(Get-FileHash .\Ploy-<version>-Setup.exe -Algorithm SHA256).Hash`
- **macOS (Terminal):** `shasum -a 256 Ploy-<version>.dmg`

Compare the result with the `.sha256` file and with the value on the download page.

## Updates

Installed copies update themselves:

- **Windows** reads `releases.win.json` and its packages from the latest release.
- **macOS** reads the signed feed on Ploy's site, which points at the archive in the matching release here.

Update packages are signed or hashed and checked before they are installed.

## Reporting a problem

See https://ploy.brunescco.com for support.
