# OTA Updates

Over-the-air update system for the NIX robot fleet.

## Architecture

The OTA system uses `lumos_agent` running on the robot to pull and apply updates:

```
[GitLab CI] --build--> [Package Registry] <--poll-- [lumos_agent on robot]
```

## Deployment Flow

1. Push code to GitLab repository
2. CI pipeline builds and packages the update
3. `lumos_agent` polls for new versions
4. Agent downloads, verifies, and applies the update
5. Systemd service restarts the updated component

## Manual OTA Trigger

```bash
# On the robot, trigger an immediate check
systemctl start lumos-agent-ota

# Check update status
systemctl status lumos-agent

# View agent logs
journalctl -u lumos-agent -f
```

## Agent Configuration

The agent is configured via `/etc/lumos/agent.yaml` on the robot:

```yaml
server: https://git.lumosbot.tech
project: lumos/lumos_analysis
check_interval: 300  # seconds
auto_update: true
```

For detailed agent architecture, see `lumos_agent/CLAUDE.md`.
