# RustDesk for Arch/OpenRC: unattended Wayland, pinned ID and password

This folder rebuilds the upstream RustDesk 1.5.3 DRM/KMS unattended Wayland
build as an Arch/Artix package, plus the system changes that keep one device ID
and one permanent password across reboots.

## What it gives you

- **No consent prompt on Wayland.** The upstream DRM/KMS build captures the
  screen directly. It does not use the xdg-desktop-portal dialog.
- **Autostart.** The root service `rustdesk` runs at boot from the OpenRC
  `default` runlevel. No login is needed.
- **Same ID and password after every reboot.** One canonical identity lives in
  `/etc/rustdesk/identity/RustDesk.toml`. `rustdesk-pin-id` copies it to root,
  the greeter and the desktop user. The `rustdesk-identity` boot guard re-applies
  it to root, the greeter and each desktop user before the display manager
  starts.
- **Your own settings stay.** RustDesk keeps two files. `RustDesk.toml` holds the
  ID, the password and the keys. `RustDesk2.toml` holds the GUI settings
  (trusted devices, approval mode, unlock PIN). The boot guard copies only
  `RustDesk.toml`, so your GUI settings survive a reboot.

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
sudo pacman -U rustdesk-unattended-wayland-1.5.3-6-x86_64.pkg.tar.zst
sudo rustdesk-pin-id
```

`rustdesk-pin-id` takes the ID and password from
`~/.config/rustdesk/RustDesk.toml`, stages them as the canonical copy, and
restarts the service. After that, reboot to check the greeter scope.

## Change the password later

Set the new password in the RustDesk GUI, then run `sudo rustdesk-pin-id`
again. If you do not, the boot guard restores the old password at the next
boot.

`rustdesk-pin-id` stops when nothing has a permanent password. Without one,
RustDesk makes a new temporary password at each start, and that password
changes at every reboot.

## The password you set in the GUI stays

When the pinned file in `/etc/rustdesk/identity` has no permanent password but
a scope does (root, the greeter or a desktop user), the boot guard takes that
password into the pinned file, then copies it to every scope. A reboot no
longer puts the old empty file back, and one password works everywhere.
The guard only does this when the `enc_id` (the device ID) is the same, so it
never mixes two identities.

## Restore an older password

```sh
sudo rustdesk-pin-id --restore-password /path/to/backup.tar.zst
```

This copies the password hash and salt from an old `RustDesk.toml` inside a
`.tar.zst` backup, then checks that the build loads it.

## Notes

- The package does not ship any secret. The identity files are created on the
  host by `rustdesk-pin-id`, mode 600, owner root.
- The boot guard writes `RustDesk.toml` in each scope, and nothing else. It
  never writes `RustDesk2.toml`, so the GUI settings stay as you set them. When
  the pinned file has no password and a scope has one, it keeps that password.
- Run `rustdesk-pin-id` again after you change the password in the GUI. It
  makes the new identity the canonical one.
- `rustdesk-openrc` owns `/etc/init.d/rustdesk`. This package owns
  `/etc/init.d/rustdesk-identity` and `/usr/bin/rustdesk-pin-id`.
- The upstream binary is AGPL-3.0-only. This folder holds packaging only.
