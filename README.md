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
| [Design](docs/design.md)                             | Scope, constraints, identification engine, data, architecture |
| [Roadmap](docs/roadmap.md)                           | Phases, gates and what remains to be done                    |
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

### Why a custom database image

The app needs two PostgreSQL extensions in the same database: **PostGIS** (observation
places, geographic queries) and **pgvector** (species embeddings, similarity search for photo
identification). An extension must be installed in the image before `CREATE EXTENSION` can
enable it, and no published image has both for amd64 and arm64:

| Image                | PostGIS | pgvector | arm64 |
| -------------------- | ------- | -------- | ----- |
| `postgres`           | no      | no       | yes   |
| `postgis/postgis`    | yes     | no       | no    |
| `pgvector/pgvector`  | no      | yes      | yes   |

`alitschgy/dexterite-db` is therefore the official `postgres:18-trixie` image plus the PostGIS
and pgvector packages of the PostgreSQL apt repository it already uses, at pinned versions,
and nothing else ([`docker/db/Dockerfile`](https://github.com/aLitschgy/dexterite-server/blob/main/docker/db/Dockerfile)
in `dexterite-server`). Installing the extensions when the container starts would need network
access at every start and would not pin their versions. The image is rebuilt with every release
of `dexterite-server`, which also picks up the fixes of the official image.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).
