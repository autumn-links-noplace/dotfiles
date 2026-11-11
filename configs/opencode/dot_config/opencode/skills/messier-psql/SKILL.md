---
name: messier-psql
description: Connect to the Messier listings database (listings_production, Aurora Postgres) with psql, read-only, using the service names in ~/.pg_service.conf. Use when you need to query Messier listing, transaction or property rows.
license: MIT
compatibility: opencode
metadata:
  workflow: debug,investigate
  audience: developers
---

# Messier psql

Messier's system of record is Aurora Postgres, database `listings_production`. Tables and ids are described on the `listings-db` sink of `MessierService.batchSaveListings` in `project/2026/data_flow/data/nodes.json5`.

## Rules

- Every production command sets `PGOPTIONS` with `default_transaction_read_only=on` and a `statement_timeout`.
- Never print or open `~/.pgpass`. Never print a `password=` or `passfile=` line from `~/.pg_service.conf`.
- Pass `-w` so psql fails instead of prompting for a password.
- Don't use `messier-gamma-writer` unless the user asks.

## Connect

`~/.pg_service.conf` defines three services. All use port 5432, database `listings_production`, user `messier_service` and `sslmode=require`. The password comes from `~/.pgpass`.

| Service | Host |
| :--- | :--- |
| `messier-production-readonly` | `production-messier-aurora-read-only.rds.compass.com` |
| `messier-gamma-readonly` | `staging-messier-aurora-read-only.rds.compass.com` |
| `messier-gamma-writer` | `staging-messier-aurora.rds.compass.com` |

```bash
PGOPTIONS='-c default_transaction_read_only=on -c statement_timeout=30000' \
  psql "service=messier-production-readonly" -w -At -F '|' -c "select 1"
```

The service is a read replica, so a row from a very recent save can be missing.

## When it fails

- **Timeout or `could not translate host name`**: the user needs Cloudflare One (Warp) on and an Okta "Production Network Access" request (auto-approved, lasts 2 hours).
- **`no password supplied` or `password authentication failed`**: `~/.pgpass` has no entry for the host. Tell the user. Don't open the file.
- **`canceling statement due to statement timeout`**: narrow the `where` and add `limit`.
- **`cannot execute ... in a read-only transaction`**: the guard worked. Don't bypass it.
