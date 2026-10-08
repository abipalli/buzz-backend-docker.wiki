# Troubleshooting

Start with the provider's own check, from the Mac:

```sh
buzz-backend-docker setup ssh://agents
```

Then find the symptom below. Agent logs are always one command away:

```sh
docker -H ssh://agents logs buzz-agent-<id>
```

| Symptom | Cause | Fix |
|---|---|---|
| No **docker** backend in Buzz Desktop | Desktop can't see the provider | Run `buzz-backend-docker setup`, then quit and reopen Buzz Desktop |
| `could not run docker` | No Docker CLI on the Mac | Install Docker Desktop, or just the CLI: `brew install docker` |
| `Permission denied (publickey)` or a hang at Start | SSH needs a passphrase or a key Desktop can't use | Use Tailscale SSH, or `UseKeychain yes` + `ssh-add --apple-use-keychain` ([SSH profiles](Appendix-SSH-profiles#variations)) |
| Start hangs or fails at login, but `ssh agents` works in a terminal after typing a password | The server requires key **and** password (`AuthenticationMethods publickey,password`) | Allow key-only logins from the tailnet, or sign in once and reuse the connection ([how](Appendix-SSH-profiles#when-the-server-also-asks-for-a-password)) |
| `Could not resolve hostname agents` | Profile missing or misspelled | Check `Host agents` in `~/.ssh/config`; `ssh agents true` must work |
| `permission denied … docker.sock` | Server user isn't in the `docker` group | `sudo usermod -aG docker you`, then log in again |
| Agent log: `invalid peer certificate: UnknownIssuer` | Relay certificate from a private CA the agent doesn't trust | Set **CA volume** / **CA file in volume** ([details](Exposing-the-relay#option-b-traefik-on-your-own-domain)) |
| Agent log: `failed to lookup address information: Name does not resolve` | The agent can't resolve the relay's name — usually because **Docker network** was set to `bridge`, Docker's default network, which skips the server's DNS | Leave **Docker network** at its default (`buzz-agents`); if the server itself can't resolve the name either, set **Extra hosts** ([Tailscale](Exposing-the-relay#option-a-tailscale-serve-recommended) or [Traefik](Exposing-the-relay#option-b-traefik-on-your-own-domain)) |
| ``the agent runtime `goose` isn't in the agent image`` | The agent uses a runtime the image doesn't contain | Choose the **Buzz agent** runtime, or build an image `FROM` the default one that adds your runtime |
| Agent log: `restricted: not a relay member` | The relay only admits listed members | Add the agent's pubkey as a member on the relay (Buzz admin) |
| `a container named buzz-agent-… exists but was not created by this provider` | Something else took the name | Remove that container yourself if it's safe; the provider never deletes containers it didn't create |
| `the agent exited during startup` | The harness stopped right away | Read the logs (command above); the container is kept until the next Start |
| Settings change doesn't apply | A running agent is never restarted by Start | Stop the agent, then Start it again |
| Desktop still shows **Shutdown** after the agent stopped | By design in protocol v1: a remote agent stays "deployed"; only the presence dot shows whether it runs | Trust the presence dot. To start it again, open a channel it's in → members sidebar → **Spawn or respawn all** |
| Agent reacts (👀 💬) but never replies | The model answered in text instead of running `buzz messages send`; text alone is never posted | Use provider v0.2.3+ (its default image includes the agent guide that teaches replying), and a model that handles tools well |
| ``llm model not found`` / ``Invalid model name`` in the agent log | The model isn't served by your OpenAI-compatible endpoint | Add it to the endpoint (e.g. LiteLLM's model list), or pick one it serves |
| Agent gone after a server reboot | Restart policy is `no` by design | Press Start again |
