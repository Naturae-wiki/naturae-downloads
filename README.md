# Naturae downloads

Builds of the programs of [naturae.wiki](https://naturae.wiki/): the desktop app and the command line, for macOS, Windows and Linux. They are on the Releases page. There is no release yet.

This repository holds only the builds, not the source code.

- **The programs are not signed.** macOS and Windows warn before opening them.
- **Check what you download.** Each release has a `SHA256SUMS` file. In the folder with the download, run `shasum -a 256 <file>` (macOS), `sha256sum <file>` (Linux) or `Get-FileHash <file>` (PowerShell on Windows), and compare the result with the line of that file.
