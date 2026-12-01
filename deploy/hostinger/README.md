# app.nobridge.co on the Hostinger VPS (since 2026-12-01)

The CRM moved from the Azure VM `vm-twenty-crm` (20.189.126.94) to the shared Hostinger VPS
`nobridge-jkt1` (177.202.252.156, Jakarta) on 2026-12-01. Downtime was about 3 minutes. The same box runs
Nobridge Sign, Nobridge Room and the Bridge Server, so a few things differ from the VM.

**Login:** `ssh hostinger` (root). The `azureuser` account exists (uid 1000, locked, docker group, and
`sudo` for `/usr/bin/docker` only) so every path and unit is the same as on the VM:
`/home/azureuser/{twenty,finance,sales-engine,crm-draft-cleanup}`, `/opt/heydeal-*`, `/opt/nobridge-*`,
`/opt/crm-draft-cleanup`, and the 14 systemd units.

## Host ports (127.0.0.1 only)

| Service | Port | Was on the VM | Set in |
|---|---|---|---|
| Twenty | **3400** | 3000 | `twenty/docker-compose.yml` |
| Finance | **3410** | 3100 | `deploy/finance/docker-compose.finance.yml` |
| Ops dashboard | **3420** | 3200 | `DASH_PORT` in `heydeal-automations-dashboard.service` |
| AI Access | 3300 | 3300 | `nobridge-ai-access.service` |
| Sales Engine | 8080 | 8080 | `sales-engine/docker-compose.yml` |

On this box 3000, 3100 and 3200 belong to the WhatsApp engine, Sign and Room. Anything that still says
`127.0.0.1:3000` would talk to the WhatsApp gateway instead of the CRM. Container-side ports did not
change. The host code that calls Twenty directly (`twclient.py`, `clienttype-sync/sync.py`,
`registry_sync.py`, `dashboard-auth.env`) uses 3400.

## Files here

- `app.caddy` → `/etc/caddy/sites/app.caddy`. The routes of `deploy/Caddyfile.unified` with the new ports,
  plus `/ai/status` blocked and an access log (`/var/log/caddy/app-access.log`) that removes
  `/ai/mcp/<token>`, `/finance/mcp/<token>`, query strings and Referer. The shared global block in
  `/etc/caddy/Caddyfile` also filters Caddy's error lines the same way. Validate as the caddy user:
  `runuser -u caddy -- caddy validate --config /etc/caddy/Caddyfile && systemctl reload caddy`.
- `twenty/docker-compose.yml` → `/home/azureuser/twenty/`. Images pinned by digest. **Never re-tag
  `postgres:16`** on this box: Room uses that tag at 16.16, and Twenty is pinned to 16.14.
- `sales-engine/docker-compose.yml` → `/home/azureuser/sales-engine/`. Its source is not in git; it
  lives only in that folder.
- Finance's compose file stays in `deploy/finance/`.

Finance and the Sales Engine call `https://app.nobridge.co` from inside their containers.
`extra_hosts: app.nobridge.co:host-gateway` sends those calls to this box's Caddy instead of DNS.

## Never run `docker compose up` in `twenty/` without service names on an empty database

The Twenty entrypoint runs `database:init:prod` when the `core` schema is missing, so an empty volume gets
a brand-new CRM. Restore first (`up -d db redis`, then `pg_restore --exit-on-error`), then start `server`.

## Deploying

`deploy-ai-access.sh`, `deploy-autopilot.sh` and `deploy-blocklist-guard.sh` default to `VM=hostinger`.
Finance: `deploy/finance/deploy-finance-image.sh` (checks Finance on 3410). Laptop tools (`tw.py`,
`twclient.py`, `db.py`, `judge.py`, `seed_blocklist.py`) reach the server as `hostinger`.

## Backups

They run at the same times as on the VM: Twenty at 03:15 UTC (azureuser cron, `/var/backups/twenty`, 14 days) and Finance at
03:30 UTC (`finance-db-backup.timer`, `~/finance/backups`, 14 kept). `/etc/logrotate.d/crm-azureuser`
rotates `~azureuser/*.log` weekly.
