# Place names

A reverse geocoder turns the position of an observation into a place name ("Bois de
Vincennes, Paris"): it is shown when checking off a species and kept with the observation.
It is optional: without it, the app shows coordinates.

Dextérité speaks the [Photon](https://github.com/komoot/photon) API
(`/reverse?lat=…&lon=…&lang=…&limit=1`), with a 3 s timeout; a failure never blocks a
check-off.

## Recommended: a self-hosted Photon

The geocoder receives the position of every observation. **Host it yourself**: positions
stay on your server, and you do not depend on someone else's service. The compose file
includes one, in the `geocoder` profile.

1. Choose the region of the index in `.env`, and tell the app to use it:

   ```sh
   COMPOSE_PROFILES=geocoder
   PHOTON_REGION=france
   DEXTERITE_GEOCODER_URL=http://photon:2322
   ```

   Instead of `DEXTERITE_GEOCODER_URL`, you can enter `http://photon:2322` in
   **Administration · Instance · Reverse geocoder**.

2. `docker compose up -d`. On first start, Photon downloads and unpacks the index of the
   region, which can take from minutes to hours: follow it with `docker compose logs -f photon`.
   Until it is ready, observations are saved without a place name.

3. Check: `docker compose exec app wget -qO- "http://photon:2322/reverse?lat=48.85&lon=2.35&limit=1"`.

The image is [`rtuszik/photon-docker`](https://github.com/rtuszik/photon-docker), a
community image (Photon publishes none): it downloads prebuilt indexes, from a community
mirror by default, and updates them every `PHOTON_UPDATE_INTERVAL`. Its README lists every
option; `PHOTON_JAVA_PARAMS=-Xmx2g` caps the memory of Photon. For scale: with the Andorra
index, Photon used about 450 MB of RAM at rest; a country or a continent needs more memory and
disk.

### Regions

Prebuilt indexes exist for these countries (name or code): `andorra` (`ad`), `argentina`
(`ar`), `austria` (`at`), `canada` (`ca`), `denmark` (`dk`), `france` (`fr`, with Monaco),
`germany` (`de`), `india` (`in`), `japan` (`jp`), `luxembourg` (`lu`), `mexico` (`mx`),
`netherlands` (`nl`), `russia` (`ru`), `slovakia` (`sk`), `spain` (`es`), `usa` (`us`); for
the continents `africa`, `asia`, `australia-oceania`, `europe`, `north-america`,
`south-america`; and for the whole `planet` (about 60 GB compressed). The list comes from the
image's README, which may have changed: check it there. Without `PHOTON_REGION`, the compose
file uses `andorra`, the smallest, so that a forgotten setting never downloads the planet.

Indexes hold names in English, French, German and the local language.

## Another Photon

Any server with the Photon API works: one you already run, or one on another machine.
Set its address in `.env` or in the administration:

```sh
DEXTERITE_GEOCODER_URL=https://photon.example.org
```

`https://photon.komoot.io` is fine for a quick try, but it is a public demo with a fair-use
policy, and it would receive the positions of your users: do not use it in production.

## Data

Place names come from OpenStreetMap, © OpenStreetMap contributors, under the
[Open Database License](https://www.openstreetmap.org/copyright).
