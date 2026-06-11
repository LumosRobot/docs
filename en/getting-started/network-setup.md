# Network Setup

The NIX robot uses a dual-network architecture: an onboard LicheePi serves as WiFi access point, and the RK3588 runs the real-time controller.

## Network Topology

```
[Phone / Laptop]
     |  WiFi
     v
[LicheePi]  192.168.1.1 (Access Point + Router)
     |  Ethernet
     v
[RK3588]    192.168.255.3:8080 (Controller)
     |
     +-- CANFD/EtherCAT --> Motors
     +-- IMU, Hand, Head sensors
```

## IP Address Reference

| Device | IP | Purpose |
|--------|-----|---------|
| LicheePi AP | `192.168.1.1` | WiFi hotspot |
| RK3588 Controller | `192.168.255.3` | Main controller HTTP API |
| Robot (wired dev) | `192.168.54.110` | Direct Ethernet for development |
| Group control | `192.168.1.123:8000` | Multi-robot web UI |
| LCM Multicast | `239.255.76.67:7667` | Internal inter-process messaging |

## Connecting from a Laptop

### Via WiFi (simple)

1. Connect to the robot's WiFi hotspot (`nix-ap-124`)
2. Add route to reach the controller:
   ```bash
   sudo ip route add 192.168.255.0/24 via 192.168.1.1
   ```
3. Verify connectivity:
   ```bash
   ping 192.168.255.3
   curl http://192.168.255.3:8080/api/status
   ```

### Via Wired Ethernet (development)

1. Connect Ethernet cable directly to the robot's controller port
2. Set your laptop to static IP `192.168.54.100/24`
3. The controller is at `192.168.54.110`

## LCM Communication

The robot uses LCM (Lightweight Communications and Marshalling) over UDP multicast for inter-process messaging. All internal components (controller, voice, SDK, LED driver) communicate via:

```
udpm://239.255.76.67:7667?ttl=255
```

To receive LCM data from a dev machine, ensure:
1. Your machine is on the same subnet as the robot
2. UDP multicast is not blocked by firewall
3. The `LCM_DEFAULT_URL` environment variable matches

## Common Network Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Can't connect to WiFi | Robot not fully booted | Wait 30s after power-on |
| `ping` fails | Missing route | `sudo ip route add 192.168.255.0/24 via 192.168.1.1` |
| LCM data not received | Firewall blocking UDP | `sudo ufw allow 7667/udp` |
| HTTP API timeout | Wrong IP | Check you're using `192.168.255.3:8080`, not `192.168.1.1` |

[LCM communication specification :octicons-arrow-right-24:](../reference/lcm-spec.md)
