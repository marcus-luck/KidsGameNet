# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Infrastructure-only repo: a single Docker Compose stack for a private kids' game network (Minecraft + TeamSpeak 6), reachable over Tailscale. No application code, build, or tests. Remote: `git@github.com:marcus-luck/KidsGameNet.git`.

## Commands

```sh
docker compose config --quiet   # validate (needs a .env; cp .env.example .env for a dry check)
docker compose up -d
docker compose logs -f <service>  # tailscale | minecraft | teamspeak
docker compose pull && docker compose up -d   # update images (all pinned to :latest)
docker attach minecraft          # MC server console (tty/stdin enabled); detach with Ctrl-p Ctrl-q
```

The TeamSpeak admin privilege key is only printed in `docker logs teamspeak` on first start.

## Architecture

- `tailscale` owns the network namespace. `minecraft` and `teamspeak` use `network_mode: service:tailscale`, so they have **no networking of their own** — any port publishing goes on the `tailscale` service's `ports:`, never on the other two (Compose rejects `ports` with `network_mode: service:`). Removing that `ports:` block makes the stack tailnet-only.
- Services sharing the namespace must not bind conflicting ports (MC 25565; TS 9987/udp, 30033/tcp, 10080/tcp query).
- All state lives in named volumes (`tailscale-state`, `minecraft-data`, `teamspeak-data`). Tailscale state persists, so `TS_AUTHKEY` only matters on first join.
- Config flows from `.env` (gitignored) via `${VAR:-default}` in the compose file. When adding a variable, add it to both `docker-compose.yml` (with a default) and `.env.example`.
- Minecraft (`itzg/minecraft-server`) is configured entirely by env vars — see that image's docs rather than editing `server.properties` inside the volume. Whitelist is enforced; players are listed in `MC_WHITELIST`.
- TeamSpeak 6 server is a beta image (`teamspeaksystems/teamspeak6-server`); its env var names and data path (`/var/tsserver`) may change between releases.

## Conventions

- Timezone is Pacific (`America/Los_Angeles`, Portland, OR); keep `TZ` consistent across services.
- The working copy sits in OneDrive on Windows; git warns about CRLF conversion. Don't commit `.env` or anything with the Tailscale auth key.
