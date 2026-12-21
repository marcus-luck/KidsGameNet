# KidsGameNet

Private Minecraft (Java + Bedrock) + TeamSpeak 3 server for the kids, reachable over Tailscale.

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

- **Minecraft (Java):** add server `kids-game-net` (or its Tailscale IP)
- **Minecraft (Bedrock, Windows/phone/tablet):** install Tailscale on the device and sign in, then in Minecraft go to Play → Servers → Add Server, with address `kids-game-net` and port `19132`. Players sign in with their normal Xbox/Microsoft account and don't need a Java account. The first time they connect, Minecraft may ask whether to trust the server. Accept it: that's expected, because the server doesn't use HTTPS.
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

Bedrock players come in through the Geyser + Floodgate plugins and show up in-game with a `.` in front of their gamertag (e.g. `.KidGamertag`). Use that name for `MC_OPS` or `/op`. Consoles (Xbox/Switch/PlayStation) can't join, because they can't run Tailscale.

After a brand-new Minecraft Java release, Geyser can take a few days to catch up. If Bedrock joins break after an update, set `MC_VERSION` in `.env` to the previous version until a new Geyser build comes out.
