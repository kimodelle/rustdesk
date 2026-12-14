# RustDesk for Arch/OpenRC: unattended Wayland

This folder rebuilds the upstream RustDesk 1.5.3 DRM/KMS unattended Wayland
build as an Arch/Artix package.

## What it gives you

- **No consent prompt on Wayland.** The upstream DRM/KMS build captures the
  screen directly. It does not use the xdg-desktop-portal dialog.
- **Autostart.** The root service `rustdesk` runs at boot from the OpenRC
  `default` runlevel. No login is needed.
- **Nothing else.** The package ships no identity file and no boot hook. Each
  scope (root service, greeter, desktop user) keeps its own `RustDesk.toml`, and
  nothing rewrites it at boot. This is the same layout as the MacPro
  workstation, which runs 1.5.3-1.

RustDesk keeps two files per scope. `RustDesk.toml` holds the ID, the permanent
password and the keys. `RustDesk2.toml` holds the GUI settings (trusted devices,
approval mode, unlock PIN).

## Build

```sh
cd arch-openrc
makepkg -f
```

`makepkg` needs `rustdesk-unattended-wayland-1.5.3-x86_64.deb` from
[rustdesk.com](https://rustdesk.com) (the download named *unattended Wayland*)
in this folder.

## Install

```sh
sudo pacman -U rustdesk-unattended-wayland-1.5.3-7-x86_64.pkg.tar.zst
```

Then set the permanent password once in the RustDesk GUI. Reboot to check the
login screen.

## Upgrade from 1.5.3-2 to 1.5.3-6

Those builds shipped a boot guard (`/etc/init.d/rustdesk-identity`, runlevel
`boot`) and `rustdesk-pin-id`. The guard copied the old `RustDesk.toml` from
`/etc/rustdesk/identity` over the root and greeter files at each boot. That file
had no permanent password, so RustDesk made a new temporary password at each
start. That is why the password changed after a reboot.

This package removes both. On upgrade it does this:

1. Stops the guard and removes it from the `boot` runlevel.
2. Deletes `/etc/init.d/rustdesk-identity` and `/usr/bin/rustdesk-pin-id`.
3. Moves `/etc/rustdesk` to `/etc/rustdesk.backup-<date>`, so the old pinned
   files are kept.
4. Enables `rustdesk` in the `default` runlevel.

After the upgrade, set the permanent password once in the GUI. It stays, because
no boot hook writes the old file back.

## Notes

- The package does not ship any secret.
- `rustdesk-openrc` owns `/etc/init.d/rustdesk`. This package owns no
  `/etc/init.d` file.
- The upstream binary is AGPL-3.0-only. This folder holds packaging only.
