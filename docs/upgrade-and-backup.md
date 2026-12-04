# Upgrade and backup

## Backup

Everything worth keeping is in the database: accounts, observations, settings, imported
reference data. Back it up regularly, and before every upgrade:

```sh
docker compose exec -T db pg_dump -U dexterite -Fc dexterite > dexterite-$(date +%F).dump
```

Keep `.env` too (the database password), and the copies somewhere else than the server.

## Restore

On a stopped app and an empty database (a new install, or after `docker compose down -v`,
which **deletes the data**):

```sh
docker compose up -d db
docker compose exec -T db pg_restore -U dexterite -d dexterite --clean --if-exists < dexterite-2026-12-04.dump
docker compose up -d
```

## Upgrade

1. Read the release notes of the new version of this repository.
2. Back up the database (above).
3. Move to the new release and restart:

   ```sh
   git fetch --tags && git checkout v0.2.0
   docker compose pull
   docker compose up -d
   ```

The app applies the migrations of the database at startup, in one transaction each
(`docker compose logs app`). Your `.env` and the volumes are kept. To go back, restore the
backup taken before the upgrade, then check out the previous release: migrations are not
undone automatically.

A new major version of PostgreSQL in the `db` image (none yet) will come with its own
procedure in the release notes.
