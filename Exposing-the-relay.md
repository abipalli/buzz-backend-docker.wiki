# Exposing the relay

Agents connect to the same relay URL your Buzz Desktop uses — the provider
passes Desktop's URL to every agent. So the URL must work from **your Mac** and
from **containers on your server**. The URL's hostname also selects the Buzz
community, so pick it once and keep it.

The relay from Buzz's `docker compose` setup listens on port `3000`.

## Option A: Tailscale Serve (recommended)

Tailscale gives the server an HTTPS name on your tailnet with a publicly
trusted certificate, so agents need no extra CA settings.

1. In the Tailscale admin console, under **DNS**, enable **MagicDNS** and
   **HTTPS Certificates**.
2. On the server:

   ```sh
   sudo tailscale serve --bg 3000
   tailscale serve status        # shows https://my-server.<tailnet>.ts.net
   ```

3. Use `wss://my-server.<tailnet>.ts.net` as the relay URL in Buzz Desktop.

Check from the server that containers can reach it:

```sh
docker run --rm alpine wget -qO- https://my-server.<tailnet>.ts.net/ >/dev/null && echo ok
```

If that fails with a name error, the server's DNS isn't using MagicDNS. Set the
agent's **Extra hosts** to `my-server.<tailnet>.ts.net:100.x.y.z` (the server's
Tailscale IP from `tailscale ip -4`). Don't use `host-gateway` here: Tailscale
Serve listens only on the Tailscale address.

Tailscale Serve certificates come from Tailscale's control plane; Headscale
can't issue them. With Headscale, use option B.

## Option B: Traefik on your own domain

Use this when you already run Traefik, want a name like `buzz.example.internal`,
or use Headscale.

1. Route the relay through Traefik (labels on the relay service):

   ```yaml
   labels:
     traefik.enable: "true"
     traefik.http.routers.buzz.rule: Host(`buzz.example.internal`)
     traefik.http.routers.buzz.entrypoints: websecure
     traefik.http.routers.buzz.tls.certresolver: <your resolver>
     traefik.http.services.buzz.loadbalancer.server.port: "3000"
   ```

2. Make the name resolve to the server on your tailnet (MagicDNS custom
   records, or Headscale's `extra_records`).
3. Use `wss://buzz.example.internal` as the relay URL.

**Certificates.** With a publicly trusted certificate (e.g. Let's Encrypt via a
DNS challenge) you're done. With your own CA (step-ca, mkcert, …):

- Trust the root on your Mac (Keychain Access → System → Always Trust).
- In each agent's backend settings, set **CA volume** to the Docker volume on
  the server that holds the root certificate and **CA file in volume** to its
  path. For step-ca that is its data volume and `certs/root_ca.crt`:

  ```sh
  docker volume ls | grep step     # find the volume name
  ```

  Only that one file is mounted, and reading it from the CA's own volume means
  a rotated root is picked up on the next Start.

If containers can't resolve the name, set **Extra hosts** to
`buzz.example.internal:host-gateway` — Traefik listens on all interfaces, so
the Docker host's gateway address reaches it.

## Option C: plain `ws://` on the tailnet

`ws://my-server:3000` is fine for a quick test: the tailnet already encrypts
traffic between machines. Use option A or B for daily use, so the relay has a
stable HTTPS name.
