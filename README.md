<h1 align="center">Glance</h1>

<p align="center">
  <b>A photo gallery and viewer that stays on your computer.</b><br>
  The photo app of <a href="https://github.com/znraznra/lapin-ux">Lapin UX</a>, a desktop you already know how to use.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
  <img alt="Status: preview" src="https://img.shields.io/badge/status-preview-orange">
  <img alt="Built with Rust" src="https://img.shields.io/badge/built%20with-Rust-b7410e">
  <img alt="Platform: Arch Linux" src="https://img.shields.io/badge/platform-Arch%20Linux-1793d1">
</p>

Glance shows the pictures in your usual folders as a gallery grouped by date, and opens any picture you double-click in the file manager in a simple viewer. No cloud, no accounts, nothing goes over the network. It lives in its own repository so it can be updated apart from the rest of Lapin UX, and Lapin UX's `install.sh` installs it for you.

> **Preview.** Everything below is built and has unit tests, but the window itself still needs a check on real hardware. See the [test checklist](TESTING.md).

## Features

- **Gallery.** Grouped by year, month or day, square or own-proportion tiles, a size slider down to a reel, Favorites, Recents, Screenshots and Animated GIFs.
- **Your folders.** Pictures, Downloads, Desktop and Documents, plus any folder you add.
- **Albums.** Make, rename and delete albums. Removing a photo from an album never deletes the file.
- **Viewer.** Previous and next, filmstrip, full screen, slideshow, turn left or right, simple edits saved as a copy, Mark up in Lapin UX's snip editor when it is installed, Rename, Delete (to the Recycle Bin) and Open file location.
- **Hidden.** Hide pictures from every other section. With a password, hidden pictures are encrypted on disk.
- Follows the system's light or dark theme.

## Quick start

You need Arch Linux or an Arch-based distribution. Lapin UX installs Glance on its own. To build it by itself:

```sh
git clone https://github.com/znraznra/glance.git
cd glance/packaging/arch
makepkg -si
```

- **Want it gone?** Run `sudo pacman -R glance`. Your settings stay in `~/.config/dev.lapinux.Glance`, and hidden pictures stay in `~/.local/share/dev.lapinux.Glance`.
- **Coming from Photos?** Glance moves Photos' favorites, albums, settings and Hidden vault to its own folders the first time it starts.
- **Something broke?** The [test checklist](TESTING.md) says what to check, then [open an issue](https://github.com/znraznra/glance/issues/new/choose).

## Keyboard shortcuts

| Key | What happens |
|---|---|
| Left / Right | Previous / next photo |
| Esc | Back to the gallery, stop the slideshow, or clear the selection |
| Ctrl + A | Select all loaded photos |
| Shift + click | Select a range |
| Ctrl + click | Add or remove one photo |

## Building for development

```sh
cargo build
cargo test
```

A plain `cargo build` uses the libraries as published. The package build also applies Lapin UX's patches (screen readers, text contrast, drag and drop) inside a private cargo home, so test those through `makepkg`. The title bar, list styles and crash log come from `lapin-ux-ui` and `lapin-ux-core`, pinned to one Lapin UX commit in `Cargo.toml`.

## Documentation

| | |
|---|---|
| [Technical reference](docs/TECHNICAL.md) | How the app is built |
| [Work log](docs/WORKLOG.md) | The days it was worked on |
| [Testing](TESTING.md) | How to check a change before a pull request |
| [Credits](CREDITS.md) | Third-party parts and trademarks |
| [Contributing](CONTRIBUTING.md) | How to help, and the [Code of Conduct](CODE_OF_CONDUCT.md) |

## License

Copyright © 2026 Znra. Glance is released under GPL-3.0-only, the same licence as the Lapin UX crates it builds on. The full text is in [LICENSE](LICENSE). Third-party parts keep their own licences, listed in [CREDITS.md](CREDITS.md).

Glance is an independent project, not affiliated with or endorsed by Microsoft. It ships no Microsoft logos, artwork or proprietary fonts.
