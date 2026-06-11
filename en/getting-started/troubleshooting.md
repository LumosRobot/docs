# Troubleshooting

Common operational issues and their solutions.

## Robot Won't Stand

| Symptom | Check | Action |
|---------|-------|--------|
| No response to gamepad | Gamepad battery/pairing | Re-pair: hold Home + A for 5s |
| Motors not responding | CANFD bus status | Check `dmesg \| grep can` on controller |
| Falls immediately | IMU calibration | Restart controller; wait for IMU init |

## Motor Issues

| Symptom | Check | Action |
|---------|-------|--------|
| Single motor not moving | Motor cable connection | Re-seat CANFD/EtherCAT connector |
| Motor overheating | Ambient temperature, load | Let cool 10 min; check ventilation |
| Jerky motion | PID tuning, encoder noise | Run system identification; recalibrate |
| Motor error LED | Motor driver fault | Check `motor-driver-st/MEMORY.md` for error codes |

## LCM / Communication

| Symptom | Check | Action |
|---------|-------|--------|
| No LCM data on dev PC | Network route, firewall | `sudo ip route add ...`; `sudo ufw allow 7667/udp` |
| Voice commands not working | LCM channel, mic | Check `lcm_voice_cmd` channel is published |
| SDK commands ignored | Mode switch | Ensure controller is in SDK mode (not gamepad mode) |

## Build / Deployment

| Symptom | Check | Action |
|---------|-------|--------|
| `cmake` fails | Dependencies | `sudo apt install build-essential cmake libboost-all-dev` |
| Cross-compile errors | Toolchain path | Verify `aarch64-linux-gnu-gcc` is in PATH |
| `make` error: RKNN | NPU SDK not installed | Install RKNN SDK from Rockchip |
| Controller crash on startup | Config mismatch | Check `config/robot.yaml` robot type matches hardware |

## WiFi / Network

| Symptom | Check | Action |
|---------|-------|--------|
| `nix-ap-124` not visible | LicheePi power | Check LicheePi is powered (separate from RK3588) |
| Connected but no internet | Expected behavior | The robot WiFi is a local network, not internet gateway |
| Can't reach `192.168.255.3` | Route missing | See [Network Setup](network-setup.md) |

## Emergency Recovery

1. **E-Stop**: Press and hold the power button for 8+ seconds (hardware cutoff)
2. **Soft stop**: Press Home button on gamepad to trigger SAFE_STOP state
3. **After a fall**: Check for mechanical damage before re-powering
4. **Controller watchdog**: The controller automatically enters safe state on communication loss

[Safety protocol :octicons-arrow-right-24:](../hardware/safety.md)
