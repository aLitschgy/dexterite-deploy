# dexterite-deploy

Run [Dextérité](https://github.com/aLitschgy/dexterite-server) on your own server with Docker
Compose: collect the animals you observe in the wild, in a dex shared by the people you invite.

A release of this repository is a set of image versions tested together:

| Release | `alitschgy/dexterite` | `alitschgy/dexterite-db` | Content                                       |
| ------- | --------------------- | ------------------------ | --------------------------------------------- |
| 0.1.0   | 0.1.0                 | 0.1.0                    | Dex kept by hand; no photos or identification |

## Quick start

```sh
git clone https://github.com/aLitschgy/dexterite-deploy.git && cd dexterite-deploy
cp .env.example .env            # set POSTGRES_PASSWORD (openssl rand -hex 32)
docker compose up -d
```

Open <http://localhost:3000> and create the administrator account. **Do it before exposing
the server**: until an account exists, whoever reaches it first becomes its administrator. Then
import the reference data, without which search finds no species.

## Documentation

| Page                                                 | Content                                                      |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| [Installation](docs/install.md)                      | Requirements, first start, first account, reference data     |
| [Configuration](docs/configuration.md)               | Every variable of `.env`, and the settings of the admin area |
| [Traefik](docs/traefik.md)                           | HTTPS through an existing Traefik                            |
| [Place names](docs/geocoder.md)                      | Optional reverse geocoder: self-hosted Photon, recommended   |
| [Reference data](docs/reference-data.md)             | Building and importing the species and names bundle          |
| [Upgrade and backup](docs/upgrade-and-backup.md)     | Upgrading, backing up and restoring the database             |
| [Third-party licenses](docs/LICENSES-THIRD-PARTY.md) | Images and data used by this deployment                      |

## Containers

| Service  | Image                          | Role                                                     |
| -------- | ------------------------------ | -------------------------------------------------------- |
| `app`    | `alitschgy/dexterite`          | API and webapp, port 3000; applies migrations at startup |
| `db`     | `alitschgy/dexterite-db`       | PostgreSQL 18 with PostGIS and pgvector                  |
| `photon` | `rtuszik/photon-docker` (opt.) | Reverse geocoder, profile `geocoder`                     |

The `inference` container (photo identification) comes with photos, in a later release.

## Changes from the scoping document

`docs/cadrage.md` is the original scoping document (French) and is kept as written. Since then:

- Images are published publicly on **Docker Hub** (`alitschgy/…`), not on GHCR.
- The database image is published as `alitschgy/dexterite-db`, built by `dexterite-server`.
- The `inference` container is left out until photos are supported. It will load the model
  only when photos are identified and free its memory when idle.
- Place names come from an optional reverse geocoder; a self-hosted Photon is recommended.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).
