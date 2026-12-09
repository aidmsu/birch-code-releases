# Birch Code — Releases

Release archive for [Birch](https://www.birch.build), one desktop app for your coding agents, on macOS and Windows.

This is a release-only repository. Each GitHub Release here carries that version's installers, portable builds and update packages, and its notes are what the landing page shows as recent releases. Downloads from the website and in-app updates come from `updates.birch.build`, not from here. The product itself is closed-source for now.

## Download

- [**birch.build**](https://www.birch.build/#download): detects your OS and architecture and links to the right installer
- [Latest release →](https://github.com/aidmsu/birch-code-releases/releases/latest)
- [All releases →](https://github.com/aidmsu/birch-code-releases/releases)

## Platforms

| Platform                          | Installer                   | Portable build                 |
| --------------------------------- | --------------------------- | ------------------------------ |
| Windows 10 or 11, x64             | `Birch-win-Setup.exe`       | `Birch-win-Portable.zip`       |
| macOS 11 or later, Apple Silicon  | `Birch-osx-arm64-Setup.pkg` | `Birch-osx-arm64-Portable.zip` |
| macOS 11 or later, Intel          | `Birch-osx-x64-Setup.pkg`   | `Birch-osx-x64-Portable.zip`   |

There is no Linux build yet. The macOS builds are signed and notarized, and the Windows build is signed. The `*.nupkg`, `RELEASES*` and `*.json` files in a release are update packages and feed data for the app's updater, not for manual download.

## Documentation

Full docs: [docs.birch.build](https://docs.birch.build/)

## Issues & Feedback

For ordinary bugs, use the [Birch community issue forms](https://github.com/BirchHQ/birch-code/issues/new/choose). Questions and ideas belong in [community Discussions](https://github.com/BirchHQ/birch-code/discussions).

## Reporting a security issue

Use [private vulnerability reporting](https://github.com/BirchHQ/birch-code/security/advisories/new). Do not open a public issue for a suspected vulnerability. See [SECURITY.md](SECURITY.md).
