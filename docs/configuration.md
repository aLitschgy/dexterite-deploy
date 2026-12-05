# Configuration

Variables go in `.env`, next to `compose.yaml`. After a change: `docker compose up -d`.

## Deployment

| Variable               | Default       | Meaning                                                                              |
| ---------------------- | ------------- | ------------------------------------------------------------------------------------ |
| `POSTGRES_PASSWORD`    | (required)    | Password of the database; letters and digits only                                    |
| `DEXTERITE_BIND`       | `127.0.0.1`   | Host address the app port is published on (`0.0.0.0`: every interface)               |
| `DEXTERITE_PORT`       | `3000`        | Host port of the app                                                                 |
| `COMPOSE_FILE`         | (unset)       | `compose.yaml:compose.traefik.yaml` to serve through [Traefik](traefik.md)           |
| `COMPOSE_PROFILES`     | (unset)       | `geocoder` to start the bundled [Photon](geocoder.md) with every `docker compose up` |
| `DEXTERITE_DOMAIN`     | (Traefik)     | Domain of the instance, e.g. `dex.example.org`                                       |
| `TRAEFIK_NETWORK`      | `dexterite-web` | Docker network shared with Traefik: created by this stack, or Traefik's own network |
| `TRAEFIK_NETWORK_EXTERNAL` | `false`   | `false`: Traefik joins the network of this stack; `true`: the app joins Traefik's existing network |
| `TRAEFIK_ENTRYPOINT`   | `websecure`   | Traefik entry point for HTTPS                                                        |
| `TRAEFIK_CERTRESOLVER` | `letsencrypt` | Traefik certificate resolver                                                         |

## Application

| Variable                   | Default       | Meaning                                                                                        |
| -------------------------- | ------------- | ---------------------------------------------------------------------------------------------- |
| `DEXTERITE_LANGUAGES`      | `en,fr`       | Languages offered (English always included)                                                    |
| `DEXTERITE_SESSION_DAYS`   | (admin: 30)   | Days without use after which a session expires (1 to 365); set, it locks the admin setting     |
| `DEXTERITE_GEOCODER_URL`   | (admin: none) | Photon-compatible [reverse geocoder](geocoder.md); set, it locks the admin setting             |
| `DEXTERITE_SECURE_COOKIES` | `true`        | Session cookie over HTTPS only. `false` only for a plain-HTTP test on the LAN                  |
| `DEXTERITE_TRUST_PROXY`    | `false`       | Trust `X-Forwarded-*` headers; `compose.traefik.yaml` sets it. Set it behind any reverse proxy |
| `LOG_LEVEL`                | `info`        | `error`, `info` or `debug`                                                                     |

## Photon (profile `geocoder`)

| Variable                 | Default      | Meaning                                                                               |
| ------------------------ | ------------ | ------------------------------------------------------------------------------------- |
| `PHOTON_REGION`          | `andorra`    | Region of the index: a country, a continent or `planet` ([list](geocoder.md#regions)) |
| `PHOTON_UPDATE_STRATEGY` | `SEQUENTIAL` | `SEQUENTIAL` (stops during the update), `PARALLEL` (twice the disk), `DISABLED`       |
| `PHOTON_UPDATE_INTERVAL` | `30d`        | How often to look for a newer index                                                   |
| `PHOTON_JAVA_PARAMS`     | (unset)      | Java options, e.g. `-Xmx2g` to cap its memory                                         |

## Administration

Administrators set the rest in the webapp, **Administration · Instance**: the instance name
(shown on the login page), a contact email, the session length (7, 30 or 90 days) and the
geocoder (unless the variables above fix them: the page then shows them read-only), and the
default language, used when the browser language is not offered.

**Administration** also shows the version of the app, of the API and of the database schema.
