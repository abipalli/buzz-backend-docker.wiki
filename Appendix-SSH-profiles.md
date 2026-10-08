# Appendix: SSH profiles

The provider's **Docker host** is an SSH address, and Docker connects by
running your normal `ssh` command, so everything in `~/.ssh/config` applies.
Put the details there once and the address everywhere else is just
`ssh://<profile>`:

| Without a profile | With a profile |
|---|---|
| `ssh://abi@my-server.tail1234.ts.net:2222` | `ssh://agents` |

Keys, ports, jump hosts and connection reuse then live in one file, and
changing servers means editing one line instead of every agent.

## The minimal profile

```sshconfig
Host agents
  HostName my-server          # MagicDNS name or Tailscale IP
  User you
```

```sh
ssh agents true                 # must succeed without prompting
docker -H ssh://agents ps       # Docker through the profile
```

## Recommended additions

```sshconfig
Host agents
  HostName my-server
  User you
  ServerAliveInterval 30        # notice dead connections
  ControlMaster auto            # reuse one connection…
  ControlPath ~/.ssh/cm-%C      # …via a short, unique socket name
  ControlPersist 10m            # …kept open for 10 minutes
```

**Why connection reuse matters:** one Start runs several `docker` commands
(inspect, run, inspect again). Without reuse each one does a full SSH
handshake; with it, only the first does. `%C` is a hash of the connection
details, which stays under macOS's socket path limit.

## Variations

**Tailscale SSH** (no keys to manage; enable with `sudo tailscale set --ssh` on
the server):

```sshconfig
Host agents
  HostName my-server
  User you
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m
```

**Regular key that has a passphrase** — Buzz Desktop can't answer prompts, so
let the macOS keychain unlock it:

```sshconfig
Host agents
  HostName my-server
  User you
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
  UseKeychain yes
  AddKeysToAgent yes
```

```sh
ssh-add --apple-use-keychain ~/.ssh/id_ed25519    # once
```

**Non-standard port:**

```sshconfig
Host agents
  HostName my-server
  User you
  Port 2222
```

**Server only reachable through another machine:**

```sshconfig
Host agents
  HostName 10.0.0.20            # address as seen from the jump host
  User you
  ProxyJump gateway             # another profile, or user@host
```

**Several servers** — one profile each, then pick per agent in Buzz Desktop
(`ssh://agents-home`, `ssh://agents-vps`):

```sshconfig
Host agents-home
  HostName home-server
  User you

Host agents-vps
  HostName vps.example.com
  User deploy

Host agents-*
  ServerAliveInterval 30
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m
```

## When the server also asks for a password

With `AuthenticationMethods publickey,password` in `sshd_config`, every login
needs a key **and** a password. Buzz Desktop can't type a password, so Starts
hang or fail at login. Two ways out:

**Recommended: key only from the tailnet.** Tailscale already authenticates
your devices, so require the password only from everywhere else. Add this at
the **end** of `/etc/ssh/sshd_config` on the server (`Match` blocks must come
after all global settings):

```sh
sudo tee -a /etc/ssh/sshd_config <<'CONF'

Match User you Address 100.64.0.0/10,fd7a:115c:a1e0::/48
    AuthenticationMethods publickey
CONF
sudo sshd -t && sudo systemctl reload ssh
```

Check which rule applies, without logging in:

```sh
sudo sshd -T -C user=you,addr=100.64.0.5,host=mac | grep -i authenticationmethods    # publickey
sudo sshd -T -C user=you,addr=203.0.113.9,host=x  | grep -i authenticationmethods    # publickey,password
```

Then `ssh agents true` from the Mac must succeed without a prompt.

**Alternative: keep both factors, sign in once.** With the connection-reuse
lines in your profile, authenticate in a terminal and Buzz Desktop reuses that
connection:

```sshconfig
Host agents
  # …
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 12h
```

```sh
ssh agents true          # type the password once
ssh -O check agents      # is the shared connection still open?
```

Starts work until the connection expires or the Mac restarts; then run
`ssh agents true` again.

Either way: being in the server's `docker` group is effectively root on that
server, so keep the key for this account on trusted devices only.

## Checking a profile

```sh
ssh -G agents | grep -E '^(hostname|user|port|controlpath) '   # what ssh will use
ssh -O check agents                                            # is a shared connection open?
buzz-backend-docker setup ssh://agents                         # end to end
```

If a profile works in your terminal but not from Buzz Desktop, the cause is
almost always a prompt Desktop can't show: a passphrase, or a new host key.
Run `ssh agents true` once in a terminal to accept the host key, and use
Tailscale SSH or the keychain setup above for passphrases.

## A Docker context (optional)

To also use the server from your own terminal without typing `-H`:

```sh
docker context create agents --docker host=ssh://agents
docker --context agents ps
```

The provider can use it too (**Docker context** = `agents`), but **Docker host**
= `ssh://agents` needs no extra step and is the recommended setting.
