# Build Guide

Building the NIX software stack.

## lumos_controller (C++20)

### Native Build (x86_64, for testing)

```bash
cd lumos_analysis/lumos_controller
mkdir -p build && cd build
cmake .. -DROBOT_TYPE=nix2
make -j$(nproc)
```

### Cross-Compile (ARM64, for deployment)

```bash
cd lumos_analysis/lumos_controller
mkdir -p build_aarch64 && cd build_aarch64
cmake .. \
  -DCMAKE_TOOLCHAIN_FILE=../cmake/aarch64-toolchain.cmake \
  -DROBOT_TYPE=nix2
make -j$(nproc)
```

### Native Build on Robot (RK3588)

```bash
cd ~/lumos_ws/lumos_controller
mkdir -p build && cd build
cmake .. -DROBOT_TYPE=nix2
make -j8
```

### Build Options

| Option | Values | Default |
|--------|--------|---------|
| `ROBOT_TYPE` | `nix2`, `nix1`, `lus2`, `lud1` | `nix2` |
| `MOTOR_BUS` | `canfd`, `ethercat` | `canfd` |
| `CMAKE_BUILD_TYPE` | `Release`, `Debug` | `Release` |

## lumos_sdk (C++)

```bash
cd lumos_analysis/lumos_sdk
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

## Python Modules

All Python modules use setuptools/pip:

```bash
# Diagnostics
cd lumos_analysis/lumos_diagnostics
pip install -e .

# System Identification
cd lumos_analysis/system_identification
pip install -e .

# Pipeline
cd lumos_analysis/lumos_pipeline
pip install -e .

# Voice
cd lumos_analysis/lumos_voice
pip install -e .
```

## Conda Environment

```bash
conda env create -f lumos_analysis/environment.yml
conda activate lumos_analysis
```

## Pre-commit Hooks

```bash
cd lumos_analysis
pre-commit install
```

[Contributing guide :octicons-arrow-right-24:](contributing.md)
