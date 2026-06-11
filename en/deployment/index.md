# Deployment

Deploying software to the NIX robot.

- [Image Flashing](image-flashing.md) — build and flash RK3588 OS images
- [OTA Updates](ota.md) — over-the-air controller and agent updates

## Quick Reference

| Component | Deploy Method |
|-----------|--------------|
| Controller binary | `scp` to RK3588 + restart |
| Voice module | `scp` + systemd restart |
| OTA Agent | GitLab CI pipeline |
| Motor firmware | STM32 flash via SWD |
