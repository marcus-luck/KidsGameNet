# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Infrastructure-only repo: a single Docker Compose stack for a private kids' game network (Minecraft + TeamSpeak 3), reachable over Tailscale. No application code, build, or tests. Remote: `git@github.com:marcus-luck/KidsGameNet.git`.

## Commands

```sh
docker compose config --quiet   # validate (needs a .env; cp .env.example .env for a dry check)
docker compose up -d
docker compose logs -f <service>  # tailscale | minecraft | teamspeak
docker compose pull && docker compose up -d   # update images (all pinned to :latest)
docker attach minecraft          # MC server console (tty/stdin enabled); detach with Ctrl-p Ctrl-q
```

The TeamSpeak admin privilege key (`token=...`) is only printed in `docker logs teamspeak` on first start.

## Architecture

- `tailscale` owns the network namespace. `minecraft` and `teamspeak` use `network_mode: service:tailscale`, so they have **no networking of their own** — any port publishing goes on the `tailscale` service's `ports:`, never on the other two (Compose rejects `ports` with `network_mode: service:`). Removing that `ports:` block makes the stack tailnet-only.
- Services sharing the namespace must not bind conflicting ports (MC 25565, Bedrock/Geyser 19132 tcp+udp; TS 9987/udp, 30033/tcp, 10011/tcp query).
- All state lives in named volumes (`tailscale-state`, `minecraft-data`, `teamspeak3-data`).
- `backup` (`offen/docker-volume-backup`) mounts every volume read-only under `/backup/<volume>` plus the Docker socket, and stops containers labelled `docker-volume-backup.stop-during-backup=true` while archiving. A new service with state needs both its volume mounted into `backup` and that label. Never label `tailscale` — the other services live in its network namespace. Archives go to `BACKUP_DIR` (OneDrive, outside the repo) so they're synced offsite; paths inside are `/backup/<volume>/...`. Tailscale state persists, so `TS_AUTHKEY` only matters on first join.
- Config flows from `.env` (gitignored) via `${VAR:-default}` in the compose file. When adding a variable, add it to both `docker-compose.yml` (with a default) and `.env.example`.
- Minecraft (`itzg/minecraft-server`) is configured entirely by env vars — see that image's docs rather than editing `server.properties` inside the volume. No whitelist by design — Tailscale is the access control.
- Bedrock clients (Windows/phones/tablets on the tailnet) join through the Geyser + Floodgate plugins, installed via the `PLUGINS` env var (latest builds fetched each start). Geyser 2.12+ defaults to the NetherNet transport: built-in HTTP signaling on 19132/tcp, WebRTC on 19132/udp. Its `config.yml` says `auth-type: online`, but at runtime it switches to floodgate because the plugin is present (check with `docker exec minecraft rcon-cli geyser dump offline`). `MC_TYPE` must therefore stay Paper/Spigot-based. Floodgate players have no Java account and get a `.` name prefix (matters for `MC_OPS`). The Floodgate key (`plugins/floodgate/key.pem`) lives in `minecraft-data`, so it's already backed up. Consoles are out of scope: they can't run Tailscale.
- TeamSpeak is deliberately TS3 (official `teamspeak` image), not TS6: TS6 requires a myTeamSpeak account login, which is a no-go for the kids. Don't "upgrade" it.

## Conventions

- Timezone is Pacific (`America/Los_Angeles`, Portland, OR); keep `TZ` consistent across services.
- The working copy sits in OneDrive on Windows; git warns about CRLF conversion. Don't commit `.env` or anything with the Tailscale auth key.
