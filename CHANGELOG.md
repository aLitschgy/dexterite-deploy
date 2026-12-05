# Changelog

A release of this repository is a set of image versions tested together.

## [Unreleased]

### Changed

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
