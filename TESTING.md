# Testing Glance

## Before a pull request

```sh
cargo build
cargo test --locked
shellcheck -S warning -s bash -e SC2034,SC2154,SC2164 packaging/arch/PKGBUILD
```

For a change that touches text rendering, screen readers or drag and drop, build the package too, since only it applies Lapin UX's library patches:

```sh
cd packaging/arch && makepkg -f
```

## On a real desktop

1. Open Glance from Start. The gallery fills from Pictures, Downloads, Desktop and Documents, grouped by date. Try the size slider, Group, the grid toggle and Source.
2. Coming from Photos: favorites, albums, added folders, settings and hidden pictures are all still there, and `~/.config/dev.lapinux.Photos` and `~/.local/share/dev.lapinux.Photos` are gone (moved to `dev.lapinux.Glance`).
3. Double-click a picture in the file manager: it opens in the viewer. Left and Right, the filmstrip, full screen, slideshow, turn, an edit saved as a copy.
4. Rename and Delete from More actions. Delete puts the picture in the Recycle Bin. Open file location opens the folder.
5. Select with click, Shift+click, Ctrl+click and Ctrl+A. Add to album, make, rename and delete an album. Add folder and Stop looking in this folder.
6. Hide a few pictures, set a password for Hidden, leave Hidden and come back: it asks for the password and the pictures show again. Remove the password: they come back to their folders.
7. Switch the system between light and dark: Glance follows.
