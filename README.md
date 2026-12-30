# Grevidy — Releases

This repository hosts the **installers** for [Grevidy](https://grevidy.com), a full-screen desktop
launcher for Windows and macOS. There's no source code here — just the [Releases](../../releases)
tab, which is what the app's auto-updater and the download links on [grevidy.com](https://grevidy.com)
both point to.

## Download

The easiest way to get Grevidy is from the website: **[grevidy.com](https://grevidy.com)**.

If you'd rather grab a file directly, see the [latest release](../../releases/latest) and pick
the installer for your platform:

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | `Grevidy-Setup-<version>-x64.exe` |
| macOS, Apple Silicon (M1/M2/M3/…) | `Grevidy-Setup-<version>-arm64.dmg` |
| macOS, Intel | `Grevidy-Setup-<version>-x64.dmg` |

Each release also ships `.blockmap` files (used for incremental auto-updates) and
`latest.yml` / `latest-mac.yml` (the manifests the app checks to find new versions) — you can
ignore those; they're not meant to be downloaded by hand.

## A couple of things worth knowing

Grevidy is currently in **pilot**, without a paid code-signing certificate yet, so:

- **Windows** will show a SmartScreen warning ("Windows protected your PC") on first run — click
  *More info* → *Run anyway*.
- **macOS** will refuse to open a `.dmg` downloaded through a browser ("Grevidy is damaged and
  can't be opened"). This isn't actual corruption — it's Gatekeeper blocking an app that isn't
  notarized yet. After moving Grevidy to Applications, run this once in Terminal:
  ```bash
  xattr -cr /Applications/Grevidy.app
  ```
  macOS users can also skip this entirely with the one-line installer on the website, which
  doesn't trigger the warning in the first place:
  ```bash
  curl -fsSL https://grevidy.com/install.sh | bash
  ```

## Updating

- **Windows** updates itself automatically in the background (checks every few hours; installs
  the next time the app fully quits or restarts).
- **macOS** doesn't auto-update yet (needs that certificate) — re-run the install command above,
  or download the latest `.dmg`, to get a newer version.

## Issues

This repo doesn't track bugs or feature requests — those live with the app itself. If something's
wrong, reach out through [grevidy.com](https://grevidy.com).
- 2026-11-13: Grevidy 1.0.0
- 2026-12-03: Grevidy 1.1.0
- 2026-12-09: Grevidy 1.2.0
- 2026-12-11: Grevidy 1.2.1
- 2026-12-15: Grevidy 1.3.0
- 2026-12-21: Grevidy 1.3.1
- 2026-12-25: Grevidy 1.3.2
- 2026-12-27: Grevidy 1.3.3
- 2026-12-29: Grevidy 1.3.4
- 2026-12-30: Grevidy 1.3.5
- 2026-12-30: Grevidy 1.3.6
- 2026-12-30: Grevidy 1.3.7
