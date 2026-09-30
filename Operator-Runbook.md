# Operator Runbook

Deeper than the [README](https://github.com/Sc00tz/sectortraders-epochii/blob/main/README.md), which is the canonical install guide and already covers first run, HTTPS with nginx, upgrades, backup/restore, admin tasks and a troubleshooting table. **Read that first.** This page covers what it doesn't: other reverse proxies, automated backups, rollback, monitoring, sizing, and hardening.

## Contents
1. [Do this before you share the URL](#do-this-before-you-share-the-url)
2. [Reverse proxies](#reverse-proxies)
3. [Backups worth having](#backups-worth-having)
4. [Upgrade and rollback](#upgrade-and-rollback)
5. [Monitoring](#monitoring)
6. [Sizing and tuning](#sizing-and-tuning)
7. [Hardening](#hardening)
8. [Failure modes](#failure-modes)

---

## Do this before you share the URL

**The first account to register becomes the admin.** It's `isAdmin: count === 0` against an empty users table — there is no invite, no token, no console bootstrap.

So the order of operations on a public host matters:

```bash
docker compose up -d --build
# ...then IMMEDIATELY register your own account at http://your-host:3000
```

If you bring the stack up on a public address and go to lunch, whoever registers first owns your server. Either register before announcing the URL, or firewall the port until you have.

To verify you got it:

```bash
docker compose exec postgres psql -U sectortraders -d sectortraders \
  -c "select id, username, is_admin from users order by id limit 5;"
```

If someone else took it, promote yourself and demote them (`update users set is_admin = ...`), or wipe and start over while there's nothing to lose.

<p align="center">
  <img src="https://raw.githubusercontent.com/Sc00tz/sectortraders-epochii/main/apps/web/public/guide/lobby.png" alt="The lobby" width="860">
  <br><em>The lobby. Admins also see Settings links and the Create a galaxy box — if you don't see those, you aren't the admin.</em>
</p>

That's the quickest visual check: **no Settings link and no "Create a galaxy" box means you didn't get admin.**

---

## Reverse proxies

Three requirements, whatever you use:

1. Proxy to the `app` container's published port.
2. **Pass WebSocket upgrades on `/socket.io`.** Without this the game loads and plays, but nothing updates live — no arriving ships, no attacks, no messages, until a manual refresh. This is the most common misconfiguration.
3. Set `SECURE_COOKIES=true` in `.env` and `docker compose up -d` once you're on HTTPS. Leave it `false` on plain HTTP or sign-in won't stick.

The server runs with `trustProxy: true`, so it reads `X-Forwarded-For` and `X-Forwarded-Proto` — send them.

### Caddy

Caddy handles WebSockets and TLS with no special configuration:

```caddy
sectortraders.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

That's genuinely all of it. Caddy gets certificates automatically and upgrades WebSockets by default.

### Traefik (compose labels)

Add to the `app` service in `docker-compose.yml` — best in an override file so `git pull` doesn't clobber it:

```yaml
services:
  app:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.st.rule=Host(`sectortraders.example.com`)"
      - "traefik.http.routers.st.entrypoints=websecure"
      - "traefik.http.routers.st.tls.certresolver=le"
      - "traefik.http.services.st.loadbalancer.server.port=3000"
```

Traefik proxies WebSockets automatically. If you put `app` on Traefik's network, drop the `ports:` mapping so it isn't reachable directly.

### nginx with TLS

The README's `location` block is correct; here it is in a complete server context with sensible timeouts:

```nginx
server {
    listen 443 ssl http2;
    server_name sectortraders.example.com;

    ssl_certificate     /etc/letsencrypt/live/sectortraders.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sectortraders.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Don't cut idle WebSockets: default is 60s, which drops quiet players.
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}

server {
    listen 80;
    server_name sectortraders.example.com;
    return 301 https://$host$request_uri;
}
```

`proxy_read_timeout` matters here. At nginx's 60-second default, a player reading the guide gets disconnected and reconnected repeatedly.

### Using a custom override file

Rather than editing tracked files, put local changes in `docker-compose.override.yml` — compose merges it automatically and `git pull` leaves it alone:

```yaml
services:
  app:
    ports: !override []          # stop publishing directly; proxy network only
  postgres:
    ports:
      - "127.0.0.1:5432:5432"    # localhost-only, for psql and dumps
```

---

## Backups worth having

The README gives you the `pg_dump` command. Three things turn that into an actual backup strategy.

**1. Automate it with retention.** A script, run from the host's crontab:

```bash
#!/usr/bin/env bash
# /usr/local/bin/st-backup.sh
set -euo pipefail
cd /srv/sectortraders                 # wherever your compose file lives
DEST=/var/backups/sectortraders
KEEP=14
mkdir -p "$DEST"
STAMP=$(date +%F-%H%M)
docker compose exec -T postgres pg_dump -U sectortraders -Fc sectortraders \
  > "$DEST/st-$STAMP.dump.partial"
mv "$DEST/st-$STAMP.dump.partial" "$DEST/st-$STAMP.dump"
ls -1t "$DEST"/st-*.dump | tail -n +$((KEEP + 1)) | xargs -r rm --
```

```cron
30 3 * * * /usr/local/bin/st-backup.sh >> /var/log/st-backup.log 2>&1
```

Writing to `.partial` and renaming on success means an interrupted dump never masquerades as a good one — the rename is atomic, so every file without `.partial` is complete.

**Run it a few hours off the daily reset**, not during it. The reset takes write locks across every port, planet and player in every galaxy; a dump at the same moment will be slow and may block play.

**2. Verify the dumps.** An unreadable backup is worse than none, because you think you're covered:

```bash
pg_restore --list /var/backups/sectortraders/st-2026-09-30-0330.dump > /dev/null && echo OK
```

Add that to the script after the rename. It parses the archive without touching your database.

**3. Get them off the box.** The dumps are worthless on the same disk as the volume they're protecting. `rclone`, `restic`, `scp` — anything:

```bash
rclone copy /var/backups/sectortraders remote:sectortraders-backups
```

### Practise a restore

Do this once, before you need it, ideally on a second host:

```bash
docker compose stop app worker          # nobody playing mid-restore
docker compose exec -T postgres pg_restore -U sectortraders -d sectortraders \
  --clean --if-exists < st-2026-09-30-0330.dump
docker compose start app worker
```

`--clean --if-exists` drops the existing objects first. **It replaces the whole database** — every account and galaxy goes back to the dump's state. There is no partial or per-galaxy restore.

---

## Upgrade and rollback

The README's upgrade steps are right. What it doesn't say is how to go back.

**Migrations are forward-only.** Drizzle generates no down-migrations, and this project ships none. Once `0010_something.sql` has run, an older image that doesn't know about those columns may or may not work — it's not tested and shouldn't be relied on.

So the rollback path is **restore the dump**, not check out the old tag:

```bash
# 1. back up FIRST — this is what makes rollback possible at all
docker compose exec -T postgres pg_dump -U sectortraders -Fc sectortraders > pre-upgrade.dump

# 2. upgrade
git pull && docker compose up -d --build

# 3. if it went wrong:
git checkout <previous-commit>
docker compose stop app worker
docker compose exec -T postgres pg_restore -U sectortraders -d sectortraders \
  --clean --if-exists < pre-upgrade.dump
docker compose up -d --build
```

The pre-upgrade dump is the only thing standing between a bad migration and starting over. Take it every time, even when the diff looks harmless.

**Check for new settings after upgrading.** New tunables appear with their defaults in existing galaxies without a migration — so a release can change how your server plays without your noticing. Skim the admin settings page, and see [Settings Reference](Settings-Reference).

---

## Monitoring

**`GET /healthz`** runs `select 1` against Postgres, so it tests the database and not just the process. Both containers have compose healthchecks; `docker compose ps` shows the state.

Point an external monitor at it:

```bash
curl -fsS https://sectortraders.example.com/healthz     # {"ok":true}
```

### Log lines worth alerting on

```bash
docker compose logs -f worker | grep -Ei "daily reset done|pg-boss error"
docker compose logs -f app    | grep -Ei "error|web build not found"
```

| Line | Means |
| --- | --- |
| `daily reset done for game <id>` | The reset ran. **Its absence for >24h is your loudest signal that something is wrong** |
| `worker running; daily reset "..." (TZ)` | Worker started with that schedule — check it's the schedule you meant |
| `pg-boss error` | Job scheduler trouble; resets and NPC ticks are at risk |
| `web build not found; serving API only` | The image built without the web bundle. Players get 404s on the UI |

The worker logs one line per galaxy per reset, so a daily `grep -c "daily reset done"` should equal your galaxy count. Manual resets from the admin page don't emit it — see [below](#failure-modes) — so this count only ever reflects the scheduled job, which is what you actually want to monitor.

### Database size

```bash
docker compose exec postgres psql -U sectortraders -d sectortraders -c "
  select pg_size_pretty(pg_database_size('sectortraders')) as total;"

docker compose exec postgres psql -U sectortraders -d sectortraders -c "
  select relname, pg_size_pretty(pg_total_relation_size(c.oid)) as size
  from pg_class c join pg_namespace n on n.oid = c.relnamespace
  where n.nspname = 'public' and c.relkind = 'r'
  order by pg_total_relation_size(c.oid) desc limit 8;"
```

Expect `visited` and `warps` to dominate — `visited` grows as one row per player per sector explored, and a 1,000-sector galaxy with 50 active players can reach 50,000 rows on its own. Messages are pruned to 30 days automatically at each reset.

---

## Sizing and tuning

### Connections

Each process runs a pool of **`max: 10`**, so `app` + `worker` is up to 20, plus pg-boss's own connections and one dedicated `LISTEN` client for realtime. Budget **~30 connections**. Postgres defaults to `max_connections = 100`, so a single stack is comfortable — but if you run several stacks against one Postgres, count them.

### Galaxy size

Defaults: **1,000 sectors**, 40% port density (~400 ports), max 200 traders, 500 turns a day.

| Players | Sectors | Why |
| --- | --- | --- |
| 2–5 | 300–500 | Small enough that you actually run into each other. 1,000 sectors with 3 players is lonely |
| 5–20 | 1,000 | The default, and well judged |
| 20–50 | 2,000–5,000 | Room for everyone to hold territory without constant collision |
| 50+ | 5,000–10,000 | Generation and the galaxy map both stay fine; `visited` is what grows |

Sector count is **fixed at creation** and cannot be changed later. Make a new galaxy instead — one database holds many, and players can be in several.

### Pace

| Setting | Effect |
| --- | --- |
| `turnsPerDay` (500) | The main pace dial. 1,000+ for a fast weekend game; 200 for a slow burn |
| `portRegenPct` (10%) | Raise it if a small group exhausts the ports before midnight |
| `RESET_CRON` / `TZ` | Put the reset at an hour that suits your players, not UTC midnight by accident |
| `inactiveDays` (30) | Removes vanished traders and frees their planets and territory. `0` keeps them forever |

For a **small friendly game**: fewer sectors, more turns, higher port regen. For a **competitive long game**: keep the defaults, leave taxes on, and let `inactiveDays` prune.

Turns don't accumulate across days — the reset sets everyone to `turnsPerDay`, so raising it doesn't create a backlog.

---

## Hardening

**Don't publish Postgres.** The compose file deliberately doesn't. If you need `psql`, bind to localhost only (`127.0.0.1:5432:5432`) or just use `docker compose exec`.

**`POSTGRES_PASSWORD` is read only when the database is first created.** Changing it later in `.env` breaks the app with an authentication error and does *not* change the database's password. Set it properly before the first start. To rotate it, change it inside Postgres (`ALTER USER`) *and* in `.env`.

**Set `SECURE_COOKIES=true` on HTTPS.** Without it the session cookie lacks `Secure` and can leak over a plain-HTTP request. The cookie is already `httpOnly` and `sameSite: lax`.

**Sessions last 30 days** and there's **no password reset** — a player who forgets theirs needs a new account. Passwords are scrypt with a per-user 16-byte salt and a 64-byte key, compared with `timingSafeEqual`, which is sound; there's just no recovery flow.

**Registration is open to anyone who can reach the server.** There's no invite system and no email verification. For a private game, put it behind your proxy's auth, a VPN, or an IP allowlist — the game itself won't gate signups. `maxPlayers` caps traders per *galaxy*, not accounts on the server.

**Back up before `docker compose down -v`.** That flag deletes the `pgdata` volume and with it every account and galaxy. There is no undo.

---

## Failure modes

The README's troubleshooting table covers the common ones. These are the subtler ones:

| Symptom | Cause | Fix |
| --- | --- | --- |
| Live updates work for some players, not others | Proxy passes WebSockets on `/` but not on a path some clients take, or an idle timeout is cutting them | Check `proxy_read_timeout`; confirm `/socket.io` upgrades |
| Players disconnected every ~60s | nginx default `proxy_read_timeout` | Raise to 3600s |
| Two resets in one day after an outage | Intended. `missed: "once"` makes the worker run one catch-up reset when it returns | Nothing — it's by design |
| NPCs frozen, resets fine | `npc-tick` failing while `daily-reset` succeeds. Ticks use `retryLimit: 0`, so failures are silent and skipped | `docker compose logs worker`; check `npcsEnabled` in galaxy settings |
| Admin "Run the daily reset now" works, but midnight never fires | The button runs in `app` and bypasses pg-boss, so it proves nothing about the scheduler | `docker compose logs worker`; check the worker is up, and that `RESET_CRON`/`TZ` are what you meant |
| Reset ran at the wrong hour | `TZ` applies to the cron schedule. Changing `TZ` moves the reset | Set `TZ` and `RESET_CRON` together, restart `worker` |
| Galaxy map blank, game otherwise fine | Client-side asset or PixiJS failure | Browser console; confirm `apps/web/dist` is in the image |
| `web build not found` in logs | Image built without the web bundle | `docker compose build --no-cache app` |
| Slow play around reset time | The reset locks every port, planet and player per galaxy | Expected; don't schedule backups at the same time |
| Disk filling steadily | `visited` growth, or accumulated dumps | Check table sizes above; add retention to your backup script |

To force a reset by hand, use the **"Run the daily reset now"** button at the top of the galaxy's admin settings page. It refills turns, restocks ports, runs planet production and NPC restocking, and players get the usual "A new day" notification.

Two things it does **not** do, both of which matter when you're diagnosing:

- **It doesn't go through the worker.** The admin route calls the reset directly in the `app` process, bypassing pg-boss entirely. So a working button tells you the reset *logic* is fine — it says nothing about whether your scheduled midnight reset will fire. If the button works but midnight doesn't, the fault is in the worker or pg-boss, not in the reset.
- **It doesn't log `daily reset done for game <id>`.** That line is emitted only by the worker's scheduled job, so your log counts stay honest and a manual reset won't mask a dead worker.

It also resets **only that galaxy**, where the scheduled job resets every galaxy on the server.

---

## See also

- [Settings Reference](Settings-Reference) — every tunable and when it takes effect
- [Architecture](Architecture) — what `app` and `worker` each do, and why realtime goes through Postgres
- [README](https://github.com/Sc00tz/sectortraders-epochii/blob/main/README.md) — install, first run, basic ops
