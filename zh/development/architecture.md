# 系统架构

## 总览

NIX 平台是一个模块化的实时人形机器人控制系统。它将 **500Hz C++ 运动控制器**（运行于 RK3588）与 **基于 Python 的工具链**（用于诊断、语音交互和移动控制）结合在一起。

```mermaid
graph TB
    subgraph "机器人 (RK3588)"
        CTRL[控制器<br/>500Hz C++]
        VOICE[语音助手<br/>Python]
        LED[LED 驱动器]
    end

    subgraph "LicheePi"
        AGENT[OTA 代理<br/>Python]
        PROXY[HTTP 代理]
    end

    subgraph "开发机 / 云端"
        SDK[SDK<br/>C++/Python]
        DIAG[诊断系统<br/>Python]
        SYSID[系统辨识<br/>Python]
    end

    subgraph "移动端"
        APP[Web 应用]
    end

    APP -->|WiFi| PROXY
    PROXY -->|HTTP| CTRL
    SDK -->|LCM/UDP| CTRL
    CTRL -->|LCM/UDP| VOICE
    CTRL -->|LCM/UDP| LED
    DIAG -->|LCM/UDP| CTRL
    AGENT -->|HTTP| CTRL
```

## 核心模块

### lumos_controller (C++20)
实时运动控制器，以 **500Hz** 运行于 RK3588，采用 SCHED_FIFO 调度。

- **状态机**：22+ 种状态（STABLE_STAND、RL_WALK、RL_RUN_AMP、BFM_MIMIC 等）
- **强化学习推理**：LSTM/MLP 策略网络在 Rockchip NPU 上通过 RKNN 运行
- **电机通信**：CANFD（2000Hz）或 EtherCAT（IgH）
- **安全监控器**：独立 10Hz 看门狗，带摔倒检测
- **多机器人支持**：NIX2、NIX1、LUS2、LUD1（编译时选择）

```
[IMU] --> [状态估计] --> [RL 策略推理] --> [PD 扭矩] --> [电机]
                             ^
[手柄/SDK 指令] -------------+
```

### lumos_sdk (C++/Python)
用于外部控制和监控的通信 SDK。

- **LCM 发布/订阅**：关节指令、状态数据、IMU 遥测
- **高级 API**：状态转换、参数设置
- **低级 API**：直接关节扭矩/位置指令

### lumos_voice (Python)
语音交互助手。

- **STT**：SenseVoice ASR 中文语音识别
- **LLM**：DeepSeek 自然对话
- **TTS**：Microsoft Edge TTS 中文语音合成
- **唤醒词**："小智" / "你好小明"

### lumos_app (Python)
移动/网页控制界面。

- **HTTP 代理**：转发指令到控制器
- **Web UI**：触摸摇杆、状态选择器、视频流
- **蓝牙**：WiFi 凭证配网

### lumos_diagnostics (Python)
健康监测与分析。

- **存储**：SQLite 参数和轨迹存储
- **跟踪**：MAE、RMSE、相位滞后、频域响应（Bode 图）
- **趋势**：参数漂移检测（CUSUM）
- **根因**：YAML 规则引擎诊断
- **报告**：HTML/JSON/PDF 可交互图表报告

## 通信架构

所有内部组件通过 **LCM over UDP 多播**通信：

```
udpm://239.255.76.67:7667?ttl=255
```

详见 [LCM 通信规范](../../en/reference/lcm-spec.md) 获取完整通道映射。

## 编译系统

| 模块 | 语言 | 构建系统 | 目标平台 |
|------|------|---------|---------|
| 控制器 | C++20 | CMake | ARM64（交叉编译） |
| SDK | C++ | CMake | x86_64 + ARM64 |
| 诊断 | Python | setuptools | 通用 |
| 语音 | Python | setuptools | ARM64 |
| App | Python | setuptools | 通用 |
| Pipeline | Python | setuptools | 通用 |
