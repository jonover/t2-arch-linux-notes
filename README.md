# Arch Linux on an Intel T2 MacBook Pro

Notes and configuration for running Arch Linux on an Intel T2 MacBook Pro.

This repository documents a working Touch Bar recovery setup and keyboard-backlight
key mappings using:

- Arch Linux with an Intel T2 kernel
- `appletbdrm` and `tiny-dfr`
- Niri compositor
- `brightnessctl`

Hardware and software behavior can vary between T2 Mac models and kernel versions.
Treat the configuration here as a reference, not a universal installer.

## Touch Bar recovery

On this machine, the Touch Bar display sometimes fails to initialize during boot.
The kernel reports errors from `appletbdrm`, including failure to retrieve display
information. When this happens, `/dev/tiny_dfr_display` is not created and
`tiny-dfr` cannot initialize the Touch Bar.

Resetting the Touch Bar USB device's configuration has recovered it.

The current recovery script is in [`scripts/touchbar-recover`](scripts/touchbar-recover).
It uses the observed USB sysfs path `/sys/bus/usb/devices/7-6`. This path may differ
on another machine or boot configuration.

## Keyboard backlight

Niri maps the Touch Bar media-layer keyboard brightness key events to the keyboard
backlight LED using `brightnessctl`.

See [`config/niri-touchbar.kdl`](config/niri-touchbar.kdl).

## Repository layout

- `scripts/` — Touch Bar recovery script
- `systemd/` — systemd service and drop-in reference files
- `config/` — Niri keybinding reference
- `docs/` — troubleshooting and diagnostic notes

## Important

The files here document this machine's configuration. Review paths, device names,
systemd dependencies, and permissions before applying them elsewhere.

Do not overwrite the distribution-provided `tiny-dfr.service`. Use systemd
drop-ins under `/etc/systemd/system/tiny-dfr.service.d/`.
