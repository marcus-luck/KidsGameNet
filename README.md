# KidsGameNet

Private Minecraft + TeamSpeak 3 server for the kids, reachable over Tailscale.

## Setup

1. Install Docker (Docker Desktop on Windows/Mac).
2. Create a Tailscale auth key at <https://login.tailscale.com/admin/settings/keys>.
3. Create your config and fill in `TS_AUTHKEY`:
   ```sh
   cp .env.example .env
   ```
4. Start it:
   ```sh
   docker compose up -d
   ```
5. Grab the TeamSpeak admin key (the `token=...` line, only shown on first start) and save it:
   ```sh
   docker logs teamspeak
   ```

## Connecting

Each player's device must be on the Tailscale network (install Tailscale and sign in / accept the share).

- **Minecraft:** add server `kids-game-net` (or its Tailscale IP)
- **TeamSpeak:** in the TeamSpeak 3 client (no account needed), connect to `kids-game-net`, then use the admin key from step 5 to claim admin

## Day to day

```sh
docker compose logs -f minecraft          # watch logs
docker compose pull && docker compose up -d   # update
docker compose down                        # stop (data is kept)
```

## Backups

The `backup` service archives all volumes nightly (`BACKUP_CRON`, default 4 AM) into `BACKUP_DIR` and keeps `BACKUP_RETENTION_DAYS` (default 14) days. Minecraft and TeamSpeak are stopped for ~15 seconds during each run.

- Back up now: `docker exec backup backup`
- Restore (example: Minecraft; for TeamSpeak swap in `teamspeak` / `teamspeak3-data`):
  ```sh
  docker compose stop minecraft
  docker run --rm -v kids-game-net_minecraft-data:/backup/minecraft-data -v "<BACKUP_DIR>:/archive:ro" alpine sh -c "find /backup/minecraft-data -mindepth 1 -delete && tar xzf /archive/<backup-file>.tar.gz -C / backup/minecraft-data"
  docker compose start minecraft
  ```

## Access

There's no Minecraft whitelist: anyone on the tailnet (or your LAN, see `ports:` in `docker-compose.yml`) with a Java Edition account can join. To invite a kid, share the Tailscale node with them.
