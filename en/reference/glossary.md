# Glossary

Common terms used across the NIX platform.

| Term | Definition |
|------|-----------|
| **CANFD** | CAN with Flexible Data-Rate — primary motor communication bus |
| **CUSUM** | Cumulative Sum — statistical method for detecting parameter drift |
| **DOF** | Degrees of Freedom — number of independently actuated joints |
| **DWT** | Deadband Width Threshold — state machine deadband for transition protection |
| **E-Stop** | Emergency Stop — immediate motor power cutoff |
| **EtherCAT** | Ethernet for Control Automation Technology — alternative motor bus |
| **FR** | Functional Requirement — from REQ.md specification |
| **IMU** | Inertial Measurement Unit — 3-axis accelerometer + gyroscope |
| **LCM** | Lightweight Communications and Marshalling — UDP multicast messaging protocol |
| **LicheePi** | Onboard WiFi access point / network router board |
| **MAE** | Mean Absolute Error — tracking accuracy metric |
| **MJCF** | MuJoCo Configuration File — robot model description format |
| **NFR** | Non-Functional Requirement — performance/reliability constraint |
| **NPU** | Neural Processing Unit — Rockchip RKNN hardware accelerator |
| **OTA** | Over-The-Air — remote software update system |
| **RK3588** | Rockchip ARM64 SoC — main robot controller |
| **RKNN** | Rockchip Neural Network — NPU inference API and model format |
| **RL** | Reinforcement Learning — policy training method for locomotion |
| **RMSE** | Root Mean Square Error — tracking accuracy metric |
| **SCHED_FIFO** | Linux real-time scheduling policy (First-In-First-Out) |
| **SysID** | System Identification — parameter estimation for motors and rigid bodies |
| **URDF** | Unified Robot Description Format — XML robot model |

## Robot Model Codes

| Code | Description |
|------|-------------|
| NIX2 | Second-gen bipedal humanoid, 21 DOF |
| NIX1 | First-gen bipedal humanoid, 21 DOF |
| LUS2 | Extended bipedal humanoid, 27 DOF (adds wrists) |
| LUD1 | Wheeled humanoid, 17 DOF (no ankles) |

## Motor Codes

| Code | Description |
|------|-------------|
| 6030 | Large motor (hip, knee, shoulder, elbow, waist) — ±102 Nm |
| 6005 | Small motor (ankle pitch/roll) — ±20 Nm |
