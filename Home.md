# buzz-backend-docker

Run your Buzz agents on your own server instead of your laptop.

```
 your Mac                                   your server
┌───────────────────────┐   tailnet    ┌────────────────────────────────┐
│ Buzz Desktop          │─────SSH─────▶│ Docker                         │
│ buzz-backend-docker   │              │  └─ buzz-agent-…  (one per agent)
└───────────────────────┘              │ Buzz relay  ◀── agents connect │
          ▲                            └────────────────────────────────┘
          └──────────── chat, presence, !shutdown ─────────┘
```

Buzz Desktop runs the provider on your Mac. The provider starts each agent as a
container on your server over SSH, then steps away; from there the agent talks
only to the relay.

## Pages

1. **[Recommended setup](Recommended-setup)** — Tailscale + an SSH profile. Start here.
2. **[Exposing the relay](Exposing-the-relay)** — Tailscale Serve (recommended) or Traefik.
3. **[Troubleshooting](Troubleshooting)** — symptoms and fixes.

Appendix: **[SSH profiles](Appendix-SSH-profiles)** — keys, ports, jump hosts, several servers.

The [README](https://github.com/abipalli/buzz-backend-docker#readme) lists every
setting.
