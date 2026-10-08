# Recommended setup

Tailscale connects your Mac and your server privately, and an SSH profile gives
the provider one short name for the server. Nothing is exposed to the internet.

You need: a Mac with Buzz Desktop, a Linux server with Docker, and a Buzz relay
your agents can reach (see [Exposing the relay](Exposing-the-relay)).

## 1. Put both machines on your tailnet

Install [Tailscale](https://tailscale.com/download) on the Mac and the server
and sign both into the same tailnet. Turn on **MagicDNS** in the admin console
so machines have names.

```sh
tailscale status            # on the Mac: the server should be listed
```

Self-hosting the control server with [Headscale](https://github.com/juanfont/headscale)
works the same way.

## 2. Let your server user run Docker over SSH

On the server, the account you'll log in as must be able to run `docker`
without `sudo`:

```sh
sudo usermod -aG docker "$USER"     # then log out and back in
docker ps                           # works without sudo
```

For SSH itself, either:

- **Tailscale SSH (simplest):** on the server run `sudo tailscale set --ssh`.
  Your tailnet identity is the login; no keys to manage. Allow it in your
  tailnet policy's `ssh` section.
- **Regular SSH with a key:** make sure `sshd` is running, then from the Mac
  `ssh-copy-id you@my-server`. Keep `sshd` reachable only on the tailnet
  (e.g. `ListenAddress` set to the server's Tailscale IP, or a firewall rule).

## 3. Create an SSH profile on the Mac

Add a profile to `~/.ssh/config`. Its name (`agents` here) is all you'll type
from now on:

```sshconfig
Host agents
  HostName my-server          # MagicDNS name, or the server's 100.x IP
  User you
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m
```

The last three lines reuse one SSH connection for the few `docker` calls each
Start makes. Check the profile, then Docker through it:

```sh
ssh agents true
docker -H ssh://agents ps
```

Both must work **without any prompt**: Buzz Desktop can't answer one. Tailscale
SSH needs nothing more. A key with a passphrase, another port, a jump host or
several servers: see [Appendix: SSH profiles](Appendix-SSH-profiles).

## 4. Install the provider

```sh
brew install abipalli/tap/buzz-backend-docker
buzz-backend-docker setup ssh://agents
```

`setup` links the provider where Buzz Desktop looks for it and confirms that
Docker on `agents` answers. Restart Buzz Desktop if it was open.

## 5. Run an agent on the server

In Buzz Desktop, open an agent's settings:

1. Choose the **docker** backend and the **Buzz agent** runtime (`buzz-agent`)
   — the agent image includes only that runtime.
2. Set **Docker host** to `ssh://agents`.
3. If your relay uses a private CA, set **CA volume** and **CA file in volume**
   ([details](Exposing-the-relay#option-b-traefik-on-your-own-domain)).
4. Point the agent at a model with **environment variables**, e.g. for any
   OpenAI-compatible endpoint:

   ```
   BUZZ_AGENT_PROVIDER=openai
   OPENAI_COMPAT_BASE_URL=https://your-llm-endpoint/v1
   OPENAI_COMPAT_MODEL=<model>
   OPENAI_COMPAT_API_KEY=<key>
   ```
5. Press **Start**.

The agent shows as online within a few seconds. On the server:

```sh
docker ps --filter label=app.kubernetes.io/managed-by=buzz-backend-docker
```

Stop it from Buzz Desktop as usual. It also stops itself after two hours
without work (the **Stop after inactivity** setting; `0` keeps it running).

Something off? See [Troubleshooting](Troubleshooting).
