# Third-party licenses: images and data

Every new image, model and dataset adds a row here. No NC (non-commercial) or "research
only" clause is accepted. The dependencies inside the Dextérité images are listed in the
`docs/LICENSES-THIRD-PARTY.md` of `dexterite-server`.

## Images

| Name                                          | Version | License                       | URL                                           | Usage                                       |
| --------------------------------------------- | ------- | ----------------------------- | --------------------------------------------- | ------------------------------------------- |
| `alitschgy/dexterite`                         | 0.1.0   | AGPL-3.0-only                 | https://github.com/aLitschgy/dexterite-server | API and webapp (`app`)                      |
| `postgres` (official image, `18-alpine`)      | 18      | PostgreSQL License, image MIT | https://github.com/docker-library/postgres    | Database (`db`)                             |
| `rtuszik/photon-docker`                       | latest  | Apache-2.0                    | https://github.com/rtuszik/photon-docker      | Optional reverse geocoder (`photon`)        |
| Photon (in `rtuszik/photon-docker`)           | latest  | Apache-2.0                    | https://github.com/komoot/photon              | Reverse geocoding                           |
| Traefik (documented, not part of the compose) | v3      | MIT                           | https://github.com/traefik/traefik            | Reverse proxy and HTTPS, in docs/traefik.md |

## Data

| Name                                      | Version         | License  | URL                                     | Usage                                         |
| ----------------------------------------- | --------------- | -------- | --------------------------------------- | --------------------------------------------- |
| OpenStreetMap, through the Photon indexes | updated monthly | ODbL-1.0 | https://www.openstreetmap.org/copyright | Place names of observations (optional Photon) |

The species and names data (GBIF, Wikidata) come with the reference bundle and are credited in
the app; see the `docs/LICENSES-THIRD-PARTY.md` of `dexterite-inference`.
