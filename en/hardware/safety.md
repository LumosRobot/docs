# Safety Protocol

## E-Stop Mechanism

The NIX robot has two layers of emergency stop:

### Hardware E-Stop
- **Press and hold power button for 8+ seconds** — hardware-level power cutoff
- This bypasses all software and immediately cuts motor power
- Use for: fire, smoke, uncontrolled motion, collision risk

### Software Safe Stop
- **Press Home button on gamepad** — triggers SAFE_STOP state
- Controller ramps down motor torque gracefully (avoids sudden collapse)
- Use for: unexpected behavior, test completion, normal shutdown

## Pre-Operation Checklist

Before each session, verify:

- [ ] Battery is charged (>30%) and securely mounted
- [ ] All motor cables are fully seated (visual inspection)
- [ ] No loose screws or structural damage visible
- [ ] Operating area is clear (3m radius minimum)
- [ ] E-Stop is reachable (gamepad in hand or power button accessible)
- [ ] Floor is level, dry, and free of obstacles
- [ ] No people within the robot's reach envelope during power-on
- [ ] IMU calibration check (robot stands stable on power-up)

## During Operation

- Keep gamepad in hand at all times during active control
- One operator per robot — no shared control
- Stop immediately if you hear unusual noise (grinding, clicking)
- Monitor battery level (LED indicator or app)
- Do not touch the robot while it is in any active state
- Keep clear of the arm/leg workspace during mimic/dance modes

## Emergency Procedures

### Robot Falls
1. Press E-Stop (Home button or power button)
2. Do NOT attempt to catch the robot — let it fall
3. Check for visible damage before re-powering
4. If any joint is bent or locked, do not force movement

### Motor Overheat
1. Controller will automatically limit torque
2. Let robot rest in idle position for 10 minutes
3. Check ambient temperature — operating range is 0-40°C

### Communication Loss
1. Controller watchdog triggers SAFE_STOP after 500ms without command
2. Robot will hold position and wait for reconnection
3. Re-establish connection before resuming operation

### Battery Critical
1. Robot will automatically enter low-power stance
2. Land and power down within 2 minutes of warning
3. Do not attempt high-dynamic moves (jump, run) on low battery

## Safety Architecture

The controller runs a **safety monitor at 10Hz** independent of the main 500Hz control loop. It checks:

- Motor torque limits (per-joint, configurable)
- Joint position limits (mechanical limits from URDF)
- Communication watchdog (500ms timeout)
- Fall detection (IMU orientation threshold)
- Battery voltage minimum

Any violation triggers an automatic transition to SAFE_STOP.

## Operating Limits

| Parameter | Limit |
|-----------|-------|
| Max walking speed | 1.2 m/s |
| Max turning rate | 1.5 rad/s |
| Operating temperature | 0-40°C |
| Max incline | 15° |
| Battery runtime | ~60 min (walking), ~90 min (standing) |
| Payload (arms) | 2 kg per arm |

[Return to Quick Start :octicons-arrow-right-24:](../getting-started/quickstart.md)
