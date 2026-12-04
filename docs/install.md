# Installation

## Requirements

- Docker Engine with the Compose plugin (`docker compose version`), on `linux/amd64` or
  `linux/arm64` (most NAS and the Raspberry Pi 4 or 5).
- Little memory: at rest, the app uses about 50 MB of RAM and the database about 60 MB (measured
  on 0.1.0, small instance). Leave a few GB of disk for the database and the reference data.
  The optional Photon geocoder needs more: see [Place names](geocoder.md).
- For use from the internet: a domain name and HTTPS, for example through
  [Traefik](traefik.md).

## First start

```sh
git clone https://github.com/aLitschgy/dexterite-deploy.git
cd dexterite-deploy
git checkout v0.1.0             # a tested release
cp .env.example .env
```

In `.env`, set `POSTGRES_PASSWORD` to a long random value made of letters and digits (it is
part of a connection URL): `openssl rand -hex 32`. Then:

```sh
docker compose up -d
docker compose ps               # app and db: healthy after a few seconds
docker compose logs app         # "Database migrations up to date", "Server listening"
```

The app listens on `127.0.0.1:3000` by default: <http://localhost:3000> from the server
itself. Other options:

- **Traefik**: follow [Traefik](traefik.md).
- **Another reverse proxy** (Caddy, nginx…): keep `DEXTERITE_BIND=127.0.0.1`, proxy to
  `127.0.0.1:3000` with HTTPS, and set `DEXTERITE_TRUST_PROXY=true`.
- **A quick test from another machine on the LAN, without HTTPS**: set `DEXTERITE_BIND=0.0.0.0`
  and `DEXTERITE_SECURE_COOKIES=false`, otherwise the browser drops the session cookie and
  login seems to do nothing. Do not keep this setup open to the internet.

## First account

The first page asks you to **set up your server**: the account created there is the
administrator. Create it right after the first start, before the server is reachable by
others: until an account exists, whoever opens the page first becomes administrator.

Nobody can sign up alone afterwards. From **Administration · Users**, create invitation links
(number of uses, expiry) and send them to the people you want to invite.

## Reference data

Search, the dex and the species pages need the species and their names. Build a reference
bundle and import it, as described in [Reference data](reference-data.md):

```sh
docker compose exec app import-reference /bundle/2026-12-03
```

## Next steps

- Name the instance and choose the default language in **Administration · Instance**.
- Show place names on observations with a [reverse geocoder](geocoder.md).
- Set up [backups](upgrade-and-backup.md#backup).
