# Changelog

A release of this repository is a set of image versions tested together.

## [Unreleased]

### Changed

- `alitschgy/dexterite` 0.1.1, whose database runs on the official `postgres:18-alpine`
  image instead of `alitschgy/dexterite-db`, which is no longer published (PostGIS and
  pgvector are no longer used). **A 0.1.0 database cannot be reused**: start from an empty one
  (`docker compose down -v` deletes it), then import the reference data again.
- Traefik: by default, this stack now creates its own `dexterite-web` network and Traefik joins
  it. To keep the app on Traefik's network as in 0.1.0, set `TRAEFIK_NETWORK=traefik` (your
  network) and `TRAEFIK_NETWORK_EXTERNAL=true` in `.env` (docs/traefik.md).

## [0.1.0] - 2026-12-04

First release: `alitschgy/dexterite` 0.1.0 and `alitschgy/dexterite-db` 0.1.0.

### Added

- `compose.yaml`: the app and its database, with health checks, the reference bundles mounted
  read-only, and an optional self-hosted Photon geocoder (profile `geocoder`).
- `compose.traefik.yaml`: HTTPS through an existing Traefik, configured from `.env`.
- `.env.example` and documentation: installation, configuration, Traefik, place names,
  reference data, upgrade and backup.
