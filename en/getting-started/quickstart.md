# Quick Start

Get your NIX robot up and walking in under 10 minutes.

## Prerequisites

- NIX robot (NIX2/NIX1/LUS2/LUD1) with charged battery
- Beitong Kunpeng 40 gamepad (included)
- Power supply connected
- [Optional] Phone/laptop for web control interface

## 1. Power On

1. Connect the battery to the robot's power input
2. Press and hold the power button on the robot's back for 3 seconds
3. Wait for the startup chime (~30 seconds) — the RK3588 controller is booting
4. The robot will enter **STABLE_STAND** state automatically if conditions are met

## 2. Connect Gamepad

1. Turn on the Beitong 40 gamepad (hold Home button for 2s)
2. The gamepad pairs automatically via 2.4GHz dongle (pre-paired)
3. Verify connection: the robot's LED should respond to gamepad input

## 3. Walk the Robot

| Button | Action |
|--------|--------|
| **Left stick** | Move: forward/backward/strafe |
| **Right stick** | Rotate: yaw left/right |
| **X** | Switch to RL_WALK state |
| **Y** | Switch to RL_RUN_AMP (fast walk) |
| **A** | Switch to BFM_MIMIC (performance) |
| **B** | Switch to ST_MIMIC (dance) |

## 4. Control via Mobile App

1. Connect to WiFi hotspot `nix-ap-124` (password: see robot label)
2. Open browser to `http://192.168.1.1:8080`
3. Use the touch joystick to control the robot

[Mobile app details :octicons-arrow-right-24:](../app/index.md)

## 5. Power Off

1. Press the **Home button** on the gamepad to trigger safe shutdown
2. Wait for the robot to enter idle position
3. Hold the power button for 5 seconds to fully power down
4. Disconnect battery

## Next Steps

- [Network setup](network-setup.md) — configure wired/wireless connections
- [Safety protocol](../hardware/safety.md) — read before extended operation
- [Troubleshooting](troubleshooting.md) — common issues and solutions
