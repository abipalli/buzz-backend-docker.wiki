# buzz-backend-docker

Run your Buzz agents on your own server instead of your laptop.

```mermaid
flowchart LR
  subgraph mac["Your Mac"]
    desktop["Buzz Desktop"]
    provider["buzz-backend-docker"]
  end
  subgraph server["Your server"]
    docker["Docker"]
    agent["buzz-agent-…<br/>one container per agent"]
    relay["Buzz relay"]
  end
  desktop -- "Start" --> provider
  provider -- "SSH over the tailnet" --> docker
  docker -- "runs" --> agent
  agent -- "chat, presence" --> relay
  desktop -- "chat, !shutdown" --> relay
```

Buzz Desktop runs the provider on your Mac. The provider starts each agent as a
container on your server over SSH, then steps away; from there the agent talks
only to the relay.

## Pages

1. **[Recommended setup](Recommended-setup)** — Tailscale + an SSH profile. Start here.
2. **[Exposing the relay](Exposing-the-relay)** — Tailscale Serve (recommended) or Traefik.
3. **[Troubleshooting](Troubleshooting)** — symptoms and fixes.

Appendix: **[SSH profiles](Appendix-SSH-profiles)** — keys, ports, jump hosts, several servers, servers that also require a password.

The [README](https://github.com/abipalli/buzz-backend-docker#readme) lists every
setting.
