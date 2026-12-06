# dexterite-deploy

Run [Dextérité](https://github.com/aLitschgy/dexterite-server) on your own server with Docker
Compose: collect the animals you observe in the wild, in a dex shared by the people you invite.

A release of this repository is a set of image versions tested together:

| Release | `alitschgy/dexterite` | Database                            | Content                                       |
| ------- | --------------------- | ----------------------------------- | --------------------------------------------- |
| 0.1.0   | 0.1.0                 | `alitschgy/dexterite-db` 0.1.0      | Dex kept by hand; no photos or identification |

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
| `db`     | `postgres:18-alpine`           | PostgreSQL 18, the official image as is                  |
| `photon` | `rtuszik/photon-docker` (opt.) | Reverse geocoder, profile `geocoder`                     |

The `inference` container (photo identification) comes with photos, in a later release.

## License

AGPL-3.0-only. See [LICENSE](LICENSE).
