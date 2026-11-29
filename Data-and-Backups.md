# 💾 Data and backups

Everything torq stores lives in one directory, `/data` in the container (`TORQ_DATA_DIR`):

| Path | Contents |
|---|---|
| `/data/torq.db` (`+ -wal, -shm`) | SQLite database (WAL mode) |
| `/data/attachments/` | Uploaded photos, manuals and invoices |
| `/data/backups/` | Automatic copies taken before each schema upgrade (newest 3 kept) |
| `/data/secret.key` | Encrypts the authenticator-app secrets of two-factor sign-in (since v1.12.0) |

> [!IMPORTANT]
> Back up `secret.key` together with the database. Without it, codes from authenticator apps stop working and users sign in with a recovery code.

## Backups

> [!WARNING]
> A copy of `/data` taken while torq is writing can contain an incomplete database. Stop the container first, or let SQLite make the copy.

**Consistent backup while torq keeps running** — the torq image is distroless and has no `sqlite3`, so a throwaway Alpine container that mounts the same volume makes the copy:

```bash
docker run --rm -v torq-data:/data alpine sh -c \
  'apk add --no-cache sqlite >/dev/null && sqlite3 /data/torq.db ".backup /data/backups/manual-$(date +%F).db"'
```

**Copy the whole volume** (with torq stopped) to a tar file:

```bash
docker stop torq
docker run --rm -v torq-data:/data:ro -v "$PWD":/backup alpine tar czf /backup/torq-$(date +%F).tgz -C /data .
docker start torq
```

On a VPS, disk snapshots from your provider (e.g. Hetzner Backups) are a simple extra layer: SQLite in WAL mode recovers cleanly from them.

## Exports

Each vehicle's **History** can be printed or exported as JSON or CSV, for archiving or when selling a vehicle. New CSV columns are always appended, so existing columns keep their positions: `hour_meter` and `hours` (v1.7.0), `vehicle_type` (v1.8.0). With an [instance name](Shop-Name-and-Logo) set, the CSV starts with an `instance` row and the JSON has `instance.name`.

## Upgrades

1. Read the [release notes](https://github.com/app-torq/torq/releases). Their **Upgrading** section says whether the release migrates the database.
2. **Back up first**, especially when a release migrates the database (v1.3.0 rebuilds several tables): stop torq and copy the volume as shown above.
3. Pull the new image and recreate the container. Schema migrations run automatically at startup and only move forward. Before each migration torq also copies the database to `/data/backups/` (newest 3 kept). Don't stop the container while a migration runs.

## Rolling back

Images are tagged `latest` and by commit (`ghcr.io/app-torq/torq:sha-<commit>`); a release's commit is shown on its release page. To go back:

1. Stop torq.
2. If the newer version migrated the database, restore your backup, or the copy in `/data/backups/` taken before the upgrade. An older version isn't meant to run on a newer schema.
3. Start the earlier image, e.g. v1.2.0 is `ghcr.io/app-torq/torq:sha-de3db198af42c812b316bd5d17351edb1a7adce6`.

---
**Related:** [Installation](Installation) · [Two-factor sign-in and passkeys](Two-Factor-Sign-In) · [Privacy notes for operators](Privacy-Notes-for-Operators)
