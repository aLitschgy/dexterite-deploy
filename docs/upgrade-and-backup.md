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

## From 0.1.0: leaving `alitschgy/dexterite-db`

Release 0.1.0 ran on `alitschgy/dexterite-db` (Debian, with PostGIS and pgvector); later
releases run on the official `postgres:18-alpine` image. The data directory cannot simply be
reused: the extensions are gone, and Alpine sorts text differently from Debian, which would
leave the text indexes inconsistent. Either start from an empty database
(`docker compose down -v` **deletes the data**, then re-import the reference data), or convert
and move the data:

1. With 0.1.0 still running, convert the database in place:

   ```sh
   docker compose exec -T db psql -U dexterite -d dexterite -v ON_ERROR_STOP=1 <<'SQL'
   BEGIN;
   ALTER TABLE observation
     ADD COLUMN latitude double precision CHECK (latitude BETWEEN -90 AND 90),
     ADD COLUMN longitude double precision CHECK (longitude BETWEEN -180 AND 180);
   UPDATE observation
     SET latitude = ST_Y(location::geometry), longitude = ST_X(location::geometry)
     WHERE location IS NOT NULL;
   ALTER TABLE observation DROP COLUMN location;
   ALTER TABLE observation
     ADD CONSTRAINT observation_location_check CHECK ((latitude IS NULL) = (longitude IS NULL)),
     ADD CONSTRAINT observation_location_precision_location_check
       CHECK (latitude IS NOT NULL OR location_precision IS NULL);
   ALTER TABLE taxon DROP COLUMN text_embedding;
   DROP EXTENSION postgis;
   DROP EXTENSION vector;
   COMMIT;
   SQL
   ```

2. Back it up (`pg_dump`, above), then `docker compose down -v`.
3. Move to the new release, start `db` alone, restore the backup (above), then start
   everything.
