# System Architecture

## Overview

The NIX platform is a modular, real-time humanoid robot control system. It combines a **500Hz C++ motion controller** on RK3588 with **Python-based tooling** for diagnostics, voice interaction, and mobile control.

```mermaid
graph TB
    subgraph "Robot (RK3588)"
        CTRL[Controller<br/>500Hz C++]
        VOICE[Voice Assistant<br/>Python]
        LED[LED Driver]
    end

    subgraph "LicheePi"
        AGENT[OTA Agent<br/>Python]
        PROXY[HTTP Proxy]
    end

    subgraph "Dev PC / Cloud"
        SDK[SDK<br/>C++/Python]
        DIAG[Diagnostics<br/>Python]
        SYSID[SysID<br/>Python]
    end

    subgraph "Mobile"
        APP[Web App]
    end

    APP -->|WiFi| PROXY
    PROXY -->|HTTP| CTRL
    SDK -->|LCM/UDP| CTRL
    CTRL -->|LCM/UDP| VOICE
    CTRL -->|LCM/UDP| LED
    DIAG -->|LCM/UDP| CTRL
    AGENT -->|HTTP| CTRL
```

## Core Modules

### lumos_controller (C++20)
Real-time motion controller running at **500Hz** on RK3588 with SCHED_FIFO scheduling.

- **State machine**: 22+ states (STABLE_STAND, RL_WALK, RL_RUN_AMP, BFM_MIMIC, etc.)
- **RL inference**: LSTM/MLP policy networks running on Rockchip NPU via RKNN
- **Motor communication**: CANFD (2000Hz) or EtherCAT (IgH)
- **Safety monitor**: Independent 10Hz watchdog with fall detection
- **Multi-robot support**: NIX2, NIX1, LUS2, LUD1 (selected at compile time)

```
[IMU] --> [State Estimation] --> [RL Policy Inference] --> [PD Torque] --> [Motors]
                                  ^
[Gamepad/SDK Commands] ----------+
```

### lumos_sdk (C++/Python)
Communication SDK for external control and monitoring.

- **LCM pub/sub**: Joint commands, state data, IMU telemetry
- **High-level API**: State transitions, parameter setting
- **Low-level API**: Direct joint torque/position commands

### lumos_voice (Python)
Voice interaction assistant.

- **STT**: SenseVoice ASR for Chinese speech recognition
- **LLM**: DeepSeek for natural conversation
- **TTS**: Microsoft Edge TTS for Chinese voice synthesis
- **Wake word**: "小智" / "你好小明"
- **LCM integration**: Triggers audio on robot state transitions

### lumos_app (Python)
Mobile/web control interface.

- **HTTP proxy**: Forwards commands to controller
- **Web UI**: Touch joystick, state selector, video feed
- **Bluetooth**: WiFi credential provisioning

### lumos_diagnostics (Python)
Health monitoring and analysis.

- **Storage**: SQLite-based parameter and trajectory store
- **Tracking**: MAE, RMSE, phase lag, frequency response (Bode)
- **Trending**: Parameter drift detection with CUSUM
- **Root cause**: YAML rule engine for diagnosis
- **Reporting**: HTML/JSON/PDF reports with interactive charts

### lumos_pipeline (Python)
Cross-module orchestration and data adaptation.

- Converts sysid outputs to diagnostics database entries
- Log parsing and format conversion
- CLI entry point (`lpx` command)

## Communication Architecture

All internal components communicate via **LCM over UDP multicast**:

```
udpm://239.255.76.67:7667?ttl=255
```

See the [LCM Communication Specification](../reference/lcm-spec.md) for the complete channel map.

## Build System

| Module | Language | Build System | Target |
|--------|----------|-------------|--------|
| Controller | C++20 | CMake | ARM64 (cross-compile) |
| SDK | C++ | CMake | x86_64 + ARM64 |
| Diagnostics | Python | setuptools | Any |
| Voice | Python | setuptools | ARM64 |
| App | Python | setuptools | Any |
| Pipeline | Python | setuptools | Any |

[Build instructions :octicons-arrow-right-24:](build.md)
