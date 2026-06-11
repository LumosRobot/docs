# Image Flashing

Building and flashing RK3588 OS images for the NIX robot.

## Quick Reference

```bash
cd make_and_flash_rk3588_image/rk3588_image_tools

# Unpack existing image
./unpack.sh update.img

# Modify contents in output/ directory
# ...

# Repack image
./pack.sh output/ new_update.img

# Flash to device (via USB)
./flash.sh new_update.img
```

## Prerequisites

- Linux host with `rkdeveloptool` installed
- USB-C cable connected to robot's RK3588 OTG port
- Robot in download mode (hold recovery button during power-on)

## Image Contents

A typical RK3588 image contains:

| Partition | Contents |
|-----------|----------|
| `uboot` | U-Boot bootloader |
| `trust` | ARM Trusted Firmware |
| `boot` | Linux kernel + device tree |
| `rootfs` | Ubuntu 24.04 root filesystem |

For detailed instructions, see `make_and_flash_rk3588_image/rk3588_image_tools/README.md`.
