# mkinitcpio-sd-zfs

A mkinitcpio hook for booting zfs-on-root systems with systemd based initrd

See `help()` in `usr/lib/initcpio/install/sd-zfs` for usage.

## dev notes

- `usr/lib/initcpio/install/sd-zfs` file consumed by mkinitcpio.
- `zfs-root-generator` is the entry point when booting the initrd.
  It reads the cmdline and injects a few systemd units
  and unit overrides that changes the boot process to
  run the next steps.
  See `systemd.generators(7)` for more information.
- `zfs-import-and-set-env` runs as a systemd service. Its job is to:

  1. import zfs pools
  2. find the root dataset from the bootfs property, if needed
  3. tell `sysroot.mount` which dataset to mount
- `sysroot.mount` mounts the given zfs dataset on `/sysroot`.
  systemd later uses pivot_root so `/sysroot` becomes `/`.
- `zfs.shutdown` is a simple script that goes in
  `/usr/lib/systemd/system-shutdown/` that is
  executed by `/usr/lib/systemd/system-shutdown`
  on shutdown which exports all zfs pools.
