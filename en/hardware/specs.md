# Hardware Specifications

## Robot Variants

| Specification | NIX2 | NIX1 | LUS2 | LUD1 |
|--------------|------|------|------|------|
| **Actuated DOF** | 21 | 21 | 27 | 17 |
| **Legs** | 6 DOF x2 | 6 DOF x2 | 6 DOF x2 | 4 DOF x2 |
| **Arms** | 4 DOF x2 | 4 DOF x2 | 7 DOF x2 | 4 DOF x2 |
| **Waist** | 1 DOF | 1 DOF | 1 DOF | — |
| **Status** | Current flagship | Legacy | Extended variant | Wheeled variant |

## NIX2 Joint Layout (21 DOF)

### Legs (6 DOF each, 12 total)

| Joint | Axis | Motor | Torque Limit |
|-------|------|-------|-------------|
| Hip Pitch | Y | 6030 | ±102 Nm |
| Hip Roll | X | 6030 | ±102 Nm |
| Hip Yaw | Z | 6030 | ±102 Nm |
| Knee | Y | 6030 | ±102 Nm |
| Ankle Pitch | Y | 6005 | ±20 Nm |
| Ankle Roll | X | 6005 | ±20 Nm |

### Arms (4 DOF each, 8 total)

| Joint | Axis | Motor | Torque Limit |
|-------|------|-------|-------------|
| Shoulder Pitch | Y | 6030 | ±102 Nm |
| Shoulder Roll | X | 6030 | ±102 Nm |
| Shoulder Yaw | Z | 6030 | ±102 Nm |
| Elbow | Y | 6030 | ±102 Nm |

### Waist (1 DOF)

| Joint | Axis | Motor | Torque Limit |
|-------|------|-------|-------------|
| Torso Yaw | Z | 6030 | ±102 Nm |

## Motor Types

| Type | Use | Position Resolution | Torque Resolution | Gear Ratio |
|------|-----|--------------------|--------------------|------------|
| **6030** | Hip, knee, shoulder, elbow, waist | 0.0004 rad/count | 0.2 Nm/count | ~30:1 |
| **6005** | Ankle pitch/roll | 0.0004 rad/count | 0.01 Nm/count | ~5:1 |

**Total motor count (NIX2)**: 17x 6030 + 4x 6005 = 21 motors

## Computing Platform

| Component | Specification |
|-----------|--------------|
| **SoC** | Rockchip RK3588 (ARM64) |
| **CPU Cores** | 4x Cortex-A76 + 4x Cortex-A55 |
| **Real-time cores** | Pinned to cores 6-7 (SCHED_FIFO) |
| **NPU** | Rockchip NPU (RKNN API) — 6 TOPS (INT8) |
| **RAM** | 8 GB LPDDR4X |
| **Storage** | 64 GB eMMC |
| **OS** | Ubuntu 24.04 (ARM64) |
| **Control frequency** | 500 Hz (<2ms deadline) |

## Sensors

| Sensor | Type | Data |
|--------|------|------|
| **IMU** | daisch (default) / lumos | 3-axis accel, 3-axis gyro, orientation quaternion |
| **Motor encoders** | Per-joint | Position, velocity, torque (via CANFD) |
| **Battery** | Voltage/current monitor | Percentage, voltage, current (via LCM) |
| **Force/Torque** | FT sensor (optional) | End-effector wrench |

## Communication

| Bus | Protocol | Speed |
|-----|----------|-------|
| **CANFD** (primary) | CAN-FD via UDP bridge | 2000 Hz (NIX2) / 1000 Hz (LUS2) |
| **EtherCAT** (IgH) | EtherCAT Master | Alternative high-speed |
| **LCM** | UDP Multicast | Internal messaging |
| **WiFi** | 802.11 via LicheePi AP | Client connectivity |
| **HTTP** | REST API (port 8080) | External control |

## Physical Properties

| Property | Value |
|----------|-------|
| **Pelvis mass** | ~1.68 kg |
| **Torso mass** | ~6.64 kg |
| **Upper leg (hip link)** | ~0.32 kg each |
| **Lower leg (knee link)** | ~1.98 kg each |
| **Upper arm** | ~0.81 kg each |
| **Forearm** | ~0.47 kg each |

[Network topology :octicons-arrow-right-24:](../getting-started/network-setup.md)
