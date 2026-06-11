# 部署

将软件部署到 NIX 机器人。

| 组件 | 部署方式 |
|------|---------|
| 控制器二进制 | `scp` 到 RK3588 + 重启 |
| 语音模块 | `scp` + systemd 重启 |
| OTA Agent | GitLab CI 流水线 |
| 电机固件 | STM32 SWD 烧录 |

详见 [English deployment docs](../../en/deployment/index.md)。
