# Roadmap

Measure the engine first, then make the dex work by hand before plugging in the AI. The mobile
app comes next. A phase starts only when the gate of the previous one is passed. The design
behind each step is in [design.md](design.md).

Each open task is tracked as a GitHub issue in its repository, grouped by a milestone named
after the phase.

| Phase | Content                              | Gate                                               | Status                         |
| ----- | ------------------------------------ | -------------------------------------------------- | ------------------------------ |
| 0     | Data and identification engine       | Top-1 / top-5 accuracy measured, thresholds calibrated | **Done** (2026-12-03)      |
| 1     | Webapp MVP, without AI               | A complete dex kept by hand                        | **Done**: release 0.1.0 (2026-12-04) |
| 2     | Photo identification (web)           | Every identification keeps the user's choice       | Next                           |
| 3     | Android app V1 (Flutter)             | Feature parity with the webapp                     | To do                          |
| 4     | Public opening                       | —                                                  | To do                          |

## Phase 0 · Data and identification engine — done

GBIF + Wikidata import (animals, English and French names), BioCLIP 2 inference service,
evaluation on iNaturalist CC0 / CC BY photos. Results: 76.6% top-1, 89.8% top-5 on random
recent observations; thresholds 0.80 / gap 0.30 / 0.40, temperature 0.86
([phase0-evaluation.md](https://github.com/aLitschgy/dexterite-inference/blob/main/docs/phase0-evaluation.md)).

## Phase 1 · Webapp MVP, without AI — done

Accounts by invitation, dex, multilingual search, manual check-off, map, administration,
reference bundles, images on Docker Hub, this deployment repository (release 0.1.0).

## Phase 2 · Photo identification (web)

Upload, top 5, validation screen, identification log, geographic prior, attribution of the
species photos.

**`dexterite-inference`**

- [ ] Species text embeddings (BioCLIP 2, 768 dimensions) for the inference service, which
      compares a photo with every species and returns the best candidates with their scores.
- [ ] Geographic prior: species per country from GBIF occurrences (CC0 / CC BY downloads only,
      download DOI cited), applied by `inference` from an optional position (Natural Earth
      countries); strength fitted on the evaluation set, "no animal" threshold calibrated.
- [x] Reference photos: 3 to 5 per species from Wikimedia Commons (Wikidata P18) and
      iNaturalist open data (CC0, public domain, CC BY or CC BY-SA), URLs and attribution only,
      exported in the bundle (format 2). Bundle 2026-12-07: 95% of the identifiable species
      have a photo, 79% have 3 to 5.
- [ ] Inference service `/v1/identify`: ONNX encoder published with the releases, the variant
      chosen by `DEXTERITE_MODEL_VARIANT` (int8 by default, fp32) downloaded into the `models`
      volume (SHA-256), loaded on demand and freed when idle.
- [ ] Ship the reference bundle and its embeddings in the image, and serve the bundle on
      `/v1/reference` (version and files, without loading the model).
- [ ] Publish `alitschgy/dexterite-inference` (amd64 and arm64) on Docker Hub on a tag.

**`dexterite-server`**

- [ ] Import the new bundle content (format 2): `taxon_media` and `taxon.identifiable`.
- [ ] Automatic import at startup from `inference` when the database is empty or older than
      its bundle, in the background, shown in the administration; can be turned off.
- [ ] Photo upload (JPEG, PNG, WebP): read EXIF (date, GPS), keep the private original, make a
      display copy without EXIF; local storage volume; license chosen per user (default in the
      account). "To identify" list; photos never validated deleted after 30 days.
- [ ] Identification: call `inference` (with the position for the prior), apply the taxonomic
      aggregation and the display thresholds.
- [x] Penpot design first: validation screen, "To identify" list, photos in the dex and on the
      species page, About and credits.
- [ ] Validation screen: candidates with reference photos and their attribution; confirm,
      pick another, search, reject. Nothing saved without the user's choice.
- [ ] Identification log (`identification`: raw top 5, `model_name`, `model_version`, choice).
- [ ] Species photos: reference photos loaded by the client from their source (a broken link
      shows the next photo, the group icon when none is left); user cover photo in the dex.
- [ ] "About and credits" page: BioCLIP 2, BioCLIP and OpenCLIP citations, datasets, photo
      authors.
- [ ] Reference data in the administration: progress of the automatic import and a button
      to run it again (replaces "coming soon" of 0.1.0).

**`dexterite-deploy`**

- [ ] Add the `inference` service, the `models` and photos volumes, and the RAM requirements
      to the documentation.
- [ ] Add `alitschgy/dexterite-inference` to the Renovate group and to the third-party
      licenses.
- [ ] Release 0.2.0 once the gate is passed.

## Phase 3 · Android app V1 (Flutter)

Same screens, camera, identification by the server, offline with a synchronisation queue.

**`dexterite-mobile`** (new repository)

- [ ] Create the repository: Flutter, AGPL-3.0, CI, F-Droid compatible (no Firebase, no Google
      Play Services).
- [ ] API client generated from the `openapi.json` of a `dexterite-server` release.
- [ ] Screens of the webapp: sign-in, dex, search, manual check-off, species pages, map.
- [ ] Camera (`camera` package), simple crop, upload, validation screen.
- [ ] Offline: local SQLite (drift) and a synchronisation queue; notification to validate
      the result when a photo has been identified.
- [ ] Translations with ARB files (`intl`), English and French.

**`dexterite-server`**

- [ ] Check that authentication suits a native client (sessions are an `HttpOnly` cookie
      today) and adapt the API if needed.

## Phase 4 · Public opening

docker compose and documentation for other hosts, name checked, F-Droid, legal notices and
GDPR reviewed.

**`dexterite-deploy`** (project-wide)

- [ ] Check the name "Dextérité" as a trademark (INPI, EUIPO, classes 9 and 42) and as a
      domain name.
- [ ] Legal review: BioCLIP 2 / TreeOfLife-200M licensing, data licenses, GDPR.
- [ ] Privacy policy and legal notices.
- [ ] Documentation for other hosts reviewed end to end.

**`dexterite-server`**

- [ ] Blur publicly the position (about 10 km grid) of threatened species (IUCN status); never
      expose precise coordinates through the public API.
- [ ] Photo storage on self-hosted S3 (Garage) as an option.
- [ ] Optional OIDC sign-in (Authentik, Keycloak).
- [ ] Translation platform (Weblate) if the community contributes.

**`dexterite-mobile`**

- [ ] Publish on F-Droid and the Play Store; push notifications through UnifiedPush if needed.
