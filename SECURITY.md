# Security Policy

Glance opens, renames, turns, edits and deletes the pictures you choose, and keeps hidden pictures in a vault encrypted with your password. Security problems matter here. Thank you for helping keep it safe.

## Supported versions

Glance is still a preview, and only the latest code on `main` is supported.

## Reporting a problem

Please don't open a public issue. Use the repository's **Security** tab and choose **Report a vulnerability** ([direct link](https://github.com/znraznra/glance/security/advisories/new)). Say what is affected, how to reproduce it, and what you think the impact is.

Glance is maintained by volunteers, so we aim to reply within a week, but can't promise it.

## What is in scope

- **The Hidden vault** in `~/.local/share/dev.lapinux.Glance/vault`: anything that leaves a hidden picture, its name or the key readable without the password, or lets files be swapped without notice.
- **Rename, turn, edit, restore and Delete**: anything that replaces or deletes a file other than the one the user chose, or that follows a link somewhere it shouldn't.
- **Picture files that make Glance run something**, or read or write outside the folders it shows.
- The **settings and lists** in `~/.config/dev.lapinux.Glance`: written where other people can read them.

## Not in scope

Problems in libcosmic, the `image` crate, RustCrypto, `gio` or Lapin UX's own crates belong to those projects. Everyday bugs go to the normal [issue tracker](https://github.com/znraznra/glance/issues).
