# Dextérité — Design

Scope, constraints, identification engine, data, architecture and legal points of the project.
The phases and what remains to be done are in [roadmap.md](roadmap.md). This document replaces
the original French scoping document (2 December 2026) and is kept up to date when a decision
changes.

## Vision and scope

Dextérité is a public, self-hostable application to collect the animals observed in the wild.
It is made of a webapp and an Android app in Flutter, built only from open-source components
and freely licensed data.

**MVP features (webapp)**

- Browse one's dex: the species seen, illustrated with one's own photos and observation places,
  filtered by group (birds, mammals, insects…), date and place.
- Check off a species by hand, without a photo, from a search on common or scientific names.
- Send a photo for analysis: the engine proposes species with a score and several reference
  photos per species to compare. The user confirms, corrects or rejects.
- Interface and species names in several languages (English and French to start with).

**Android app (phase 3)**

- Same features as the webapp, on the same API.
- Take a photo and identify it "live" from the camera, then validate.
- Offline use eventually: photos are synchronised later.

**Non-negotiable constraints**

- Code, models and data under licenses that allow public distribution, commercial included. No
  NC (non-commercial) clause and no "research only" use.
- Every species image shown carries its author, license and source.
- Every AI identification is validated by the user. The model is shipped already trained: no
  user photo is used to train, fine-tune or evaluate it.

## Identification model

The engine is [BioCLIP 2](https://huggingface.co/imageomics/bioclip-2) (MIT), used server-side
with its published weights, at a pinned revision, without retraining.

| Feature      | BioCLIP 2                                                         |
| ------------ | ----------------------------------------------------------------- |
| License      | MIT                                                               |
| Training     | TreeOfLife-200M: about 214 M images, 952 K taxa                   |
| How it works | Zero-shot: the image is compared with the reference species names |
| Architecture | ViT-L/14                                                          |

**Points of attention**

- TreeOfLife-200M is published under CC0, but some source images are probably NC. The MIT
  license is granted by the model authors. The legal risk is low for an open-source project,
  but it must be reviewed by a lawyer before any commercial use.
- The training data is unbalanced: predictions may lean towards well-represented species, and
  the model ignores location. Hence the geographic prior below.
- The BioCLIP 2, BioCLIP and OpenCLIP papers must be cited in the app ("About" page).

**Phase 0 results** ([`dexterite-inference/docs/phase0-evaluation.md`](https://github.com/aLitschgy/dexterite-inference/blob/main/docs/phase0-evaluation.md)):
on random iNaturalist observations since 2025, the right species comes first 76.6% of the time
and in the top 5 89.8% of the time, against 87,849 reference species (animal species with at
least 20 photographed observations on GBIF). Scores are well calibrated (temperature 0.86).

## Identification pipeline and validation

A photo produces 5 candidate species with a score. The interface shows 1, 3 or no proposal
depending on confidence, and nothing is saved without a choice of the user.

1. **Preprocessing.** JPEG, PNG and WebP are accepted (not HEIC: iOS browsers already send
   JPEG). The server reads the EXIF data (date, GPS) and stores it on the
   observation. It keeps the original with its EXIF, visible to its owner only, and makes a
   copy without EXIF for any shared display. The image is resized for the model.
2. **Image embedding.** BioCLIP 2 computes the image vector.
3. **Comparison with the species.** The text embeddings of every reference species are
   computed once in advance and loaded by `inference` with the model. Cosine similarity with
   every species, then softmax over all of them (the calibrated scores need the whole set, so
   no vector index would help): `inference` returns the best candidates with their scores.
4. **Geographic prior.** A list of the species observed in each country, built from GBIF
   occurrences, re-weights the scores. It is applied by `inference`, which receives the
   position (EXIF, or the one the user gives) and finds the country with the Natural Earth
   polygons: the server needs no geographic query. A species out of range is not excluded,
   only penalised: it may be migrating, escaped from captivity or poorly mapped. Its strength
   is fitted on the phase 0 evaluation set; a finer grid can come later (owner decision,
   2026-12-06).
5. **Taxonomic aggregation.** When no species stands out but several candidates share a genus
   or a family, that higher rank is proposed ("a woodpecker, _Dendrocopos_ sp.").
6. **Validation.** Each candidate is shown with 3 to 5 freely licensed reference photos. The
   user confirms, picks another candidate, searches themselves or rejects. The raw prediction,
   the model version and the final choice are logged. The log stays on the instance, for
   history and debugging, never to train the model. A photo not validated yet waits in a
   "To identify" list; one never validated is deleted after 30 days (configurable).

**Display thresholds** (calibrated in phase 0)

| Situation         | Condition                                     | Display                                         |
| ----------------- | --------------------------------------------- | ----------------------------------------------- |
| High confidence   | top score ≥ 0.80 and gap with the 2nd ≥ 0.30  | One species preselected, the user confirms      |
| Medium confidence | top score between 0.40 and 0.80               | The first 3, the user chooses                   |
| Low confidence    | top score < 0.40                              | Higher rank when possible, then manual search   |
| No animal         | very low score for every candidate            | "No animal recognised", manual entry offered    |

With these thresholds, 58% of real photos get one preselected species, right 96% of the time.

## Data: taxonomy, multilingual names, images

The reference data relies on the GBIF taxonomy, on Wikidata for names and image links, and on
Wikimedia Commons and iNaturalist open data for photos. Only CC0, CC BY and CC BY-SA are
accepted. Data is imported by versioned scripts, never by scraping an API.

| Need                                   | Source                                                                                                 | License                                   | Notes                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------- | ----------------------------------------------------------------------------------------- |
| Reference taxonomy (ids, hierarchy)    | [GBIF Backbone Taxonomy](https://hosted-datasets.gbif.org/datasets/backbone/README.html)               | CC BY 4.0                                 | The Darwin Core archive also has `VernacularName.tsv`. The GBIF key is the pivot id.      |
| Multilingual common names (main)       | [Wikidata](https://www.wikidata.org/wiki/Property:P1843), property P1843 and labels                    | CC0                                       | SPARQL queries or dump, matched on the GBIF key (P846).                                   |
| Common names (complement)              | GBIF `VernacularName.tsv`                                                                              | CC BY 4.0 at backbone level               | Each name points to its source dataset: keep that field.                                  |
| Species illustration photos            | Wikimedia Commons, through Wikidata (P18)                                                              | Per file (CC0, CC BY, CC BY-SA)           | Every version of CC BY and CC BY-SA, CC0 and public domain (PDM). Store author, license and URL. SA applies to the image itself (crops included). |
| Illustration photos and validation set | [iNaturalist Licensed Observation Images (AWS)](https://registry.opendata.aws/inaturalist-open-data)   | Per photo, **including CC BY-NC**         | Display photos: CC0, CC BY and CC BY-SA. Validation set: CC0 and CC BY only. The iNaturalist default is CC BY-NC: the filter is essential. |
| Geographic prior (species per region)  | GBIF occurrences                                                                                       | CC0, CC BY or CC BY-NC per dataset        | Filter downloads on CC0 and CC BY, and cite the DOI of the GBIF download.                 |
| Place names (reverse geocoding)        | Optional geocoder; self-hosted [Photon](https://github.com/komoot/photon) recommended (OpenStreetMap)   | ODbL (OpenStreetMap data)                 | See [geocoder.md](geocoder.md).                                                           |

**Import rules**

- iNaturalist is accessed only through the AWS open data bucket and the taxonomy archive, never
  through the website API.
- Attribution in the iNaturalist format: "© Name, some rights reserved (CC-BY)", shown under
  each photo and listed on a "Credits" page. The pipeline keeps 3 to 5 reference photos per
  species and imports only their URLs and attribution. Clients load the photos directly from
  Wikimedia Commons and the iNaturalist open data bucket: no server cache or proxy (owner
  decision, 2026-12-06), stated on the "About and credits" page. A photo that fails to load is
  hidden and the next one shown. Links are refreshed with each bundle, built with every
  inference release; photos are never looked up on the fly (the iNaturalist website API is
  ruled out).
- Exclude every NC dataset, including when an aggregator redistributes it.
- Species names are shown in the interface language. A name missing in that language is
  replaced by the scientific name, never by a name in another language. The available
  languages are chosen by the host (`DEXTERITE_LANGUAGES`, then the administration); English is
  always included.
- Interface translations use i18next (web) and Flutter ARB files (`intl`), with a free
  translation platform such as Weblate if the community contributes.

**Reference bundles.** The import pipeline runs in `dexterite-inference`, outside the instance.
It builds the GBIF taxonomy, the Wikidata names, the reference photos, the species lists per
region and the BioCLIP 2 text embeddings (no training, used by `inference` only, not
imported into the database), and exports a **reference bundle**: a
`manifest.json` and gzipped CSV files, each checked by SHA-256. The pipeline needs about 40 GB
of raw downloads and runs on the maintainer's machine, never on an instance.

From phase 2, the bundle ships **inside the `alitschgy/dexterite-inference` image**, with the
text embeddings computed from the same species list: the taxa in the database and the species
`inference` can propose always match. `inference` serves the bundle on its internal API
(`/v1/reference`, without loading the model). At startup, `app` compares that version with the
last import and, when the database is empty or older, imports it in the background, in one
transaction: a new instance is ready without any command, and upgrading the `inference` image
updates the reference data (owner decision, 2026-12-06). The administration shows the import
and can run it again. `docker compose exec app import-reference /bundle/<version>` stays for
hosts that build their own bundle (see [reference-data.md](reference-data.md)); until phase 2
it is the only way to load the data.

## Architecture and data model

One TypeScript API for web and mobile, served by the same container as the webapp. The Python
inference service runs in its own container, and PostgreSQL is at the centre. Everything is
deployed with Docker Compose, behind Traefik or any reverse proxy.

| Component  | Choice                                                                                        | Reason                                                                                   |
| ---------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Webapp     | React + Vite + TypeScript, i18next, PWA                                                       | Installable on mobile until the app exists                                               |
| API        | Node 24 + Fastify + TypeScript, OpenAPI schema; the same container serves the built webapp    | pnpm workspace in `dexterite-server`, `node:24-alpine` images                            |
| Inference  | Python + FastAPI + ONNX Runtime, separate container                                           | The BioCLIP 2 image encoder is exported once to ONNX: a light image, without PyTorch     |
| Database   | PostgreSQL 18, official `postgres:18-alpine` image, contrib extensions only                  | No image to maintain; positions are plain latitude/longitude, similarity is in `inference` |
| Photos     | Local volume, then self-hosted S3 storage (Garage)                                            | Simple migration when the app opens to the public                                        |
| Auth       | Local accounts (Argon2), sign-up by invitation; optional OIDC later                           | A third-party host can plug in Authentik or Keycloak                                     |
| Geocoding  | Optional reverse geocoder, self-hosted Photon recommended (profile `geocoder`)                | Place names without sending positions to a third-party service                           |
| Repos & CI | GitHub + GitHub Actions, public images on Docker Hub (`alitschgy/…`)                          | Public open-source project (owner decision, 2026-12-04, instead of GHCR)                 |

**Data model (main tables)**

Tables marked _(phase 2)_ do not exist yet.

| Table                        | Key fields                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `taxon`                      | `id`, `gbif_key`, `wikidata_qid`, `scientific_name`, `rank`, `parent_id`, `iucn_status`, `photo_observations`, `active`                     |
| `taxon_name`                 | `taxon_id`, `lang`, `name`, `is_preferred`, `source`, `license`                                                                             |
| `dataset`, `reference_release` | Credited datasets and the history of imported reference bundles                                                                          |
| `app_user`, `session`, `invitation` | Accounts (`email`, `locale`, …), sessions, invitation links                                                                          |
| `instance_setting`           | Settings edited in the administration                                                                                                       |
| `observation`                | `id`, `user_id`, `taxon_id`, `observed_at`, `latitude`, `longitude`, `location_precision`, `method` (manual or photo)                       |
| `taxon_media` _(phase 2)_    | `taxon_id`, `url`, `author`, `license`, `source`, `source_url`, `position`, `width`, `height`                                                     |
| `photo` _(phase 2)_          | `id`, `observation_id`, `original_key` (with EXIF, private), `display_key` (without EXIF), `license`, `is_cover`                            |
| `identification` _(phase 2)_ | `id`, `photo_id`, `model_name`, `model_version`, `candidates` (JSON: top 5 and scores), `chosen_taxon_id`, `outcome` (confirmed, corrected, rejected) |

A user's dex is a view: the distinct taxa of their observations, with the first date and the
number of observations. Each species is shown with the user's cover photo (`is_cover`) and the
map of their observations.

## Deployment

Three containers are enough, plus an optional geocoder. Responsibilities are separated in the
code, not by container. Release 0.1.0 has only `app` and `db`; `inference` comes with photos.

| Container   | Content                                                                                          | Image size                          |
| ----------- | ------------------------------------------------------------------------------------------------ | ----------------------------------- |
| `app`       | Fastify serves the API under `/api` and the Vite build of the webapp under `/`                   | About 200 MB (`node:24-alpine`)     |
| `db`        | Official `postgres:18-alpine`, used as is                                                        | About 110 MB                        |
| `inference` | FastAPI + ONNX Runtime + preprocessing, without PyTorch (phase 2)                                | About 300 MB, without the model     |
| `photon`    | Reverse geocoder, community image `rtuszik/photon-docker` (profile `geocoder`, optional)         | Index downloaded for the region     |

- `db`: only the contrib extensions of the official image (`pg_trgm`, `unaccent`, `citext`).
  PostGIS and pgvector were dropped (owner decision, 2026-12-06) to avoid publishing a custom
  image: positions are latitude/longitude columns (a map rectangle is two ranges, a grid cell of
  the geographic prior is computed from them), and the similarity with every species is a
  matrix product done by `inference`.
- `app`: the multi-stage Dockerfile builds `apps/web` and `apps/api` separately and copies both
  results into the final stage. Layers stay separate in `dexterite-server`: routes, services
  and data access in the API, and a shared `packages/domain` (types, validation rules).
- `inference` stays separate: another language, 1.5 to 2 GB of RAM, independent restarts and
  model updates, can move to a machine with a GPU. It loads the model only when a photo is
  identified and frees its memory when idle.
- The model is not in the image. The ONNX image encoder exported from BioCLIP 2 (MIT) is
  published with the releases of `dexterite-inference`; `inference` downloads the chosen
  variant on first start into a `models` volume, at a pinned version, verified by SHA-256. A
  host without Internet access can drop the file into that volume.
- The host chooses the variant with `DEXTERITE_MODEL_VARIANT`, explained in `.env.example`:
  **int8 by default** (306 MB, about 0.7 GB of RAM, 0.1 s per photo) or fp32 (1.2 GB, about
  2 GB of RAM, 0.3 s), which is more accurate: on common species the first candidate is right
  78.4% of the time against 72.5% in int8 (owner decision, 2026-12-06). The reference bundle and its embeddings are in the image (see Reference
  bundles).

**Storage on an instance** (phase 2 estimate): `inference` image about 300 MB plus about
150 MB of bundle and embeddings, model 1.2 GB (fp32) or 0.3 GB (int8) in the `models` volume;
`app` about 200 MB; the database a few hundred MB plus the observations; user photos on
top. About 2 GB in all before photos.

**Model size, server side**

| Variant                                            | Size                                    | Note                                                         |
| -------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------ |
| Full BioCLIP 2 (fp32, image + text)                | 1.71 GB (published file)                | Downloaded from Hugging Face; text is only used for import   |
| Image encoder only, ONNX                           | 1,216 MB fp32, 306 MB int8              | **Loaded by the `inference` container** (int8 by default)    |
| Species text embeddings (768 dimensions, fp16)     | about 1.5 MB per 1,000 species          | 87,849 species are about 135 MB, loaded by `inference`       |

Measured in phase 0 on CPU: about 2 GB of RAM and 0.3 s per photo with the fp32 encoder, about 0.7 GB and 0.1 s in int8 (slightly less accurate).

## Android app

The app embeds no model: identification is done by the server with BioCLIP 2, in a few
seconds. Offline, the app keeps the photos and sends them when the network is back.

- Camera with the `camera` package, simple crop, upload, then the same validation screen as on
  the web.
- Local SQLite database (drift) and a synchronisation queue: a photo taken offline stays on the
  phone, is sent and identified when the network is back, and a notification invites the user
  to validate the result.
- API client generated from the backend OpenAPI schema, so web and mobile follow one contract.
- Distribution on F-Droid as well as the Play Store: no proprietary dependency (Firebase,
  Google Play Services). Push notifications, if any, through UnifiedPush rather than FCM.

## Legal, privacy, points of attention

Before the public opening, the name must be checked and the license and GDPR points reviewed
by a lawyer.

- **App name.** Check that "Dextérité" is available as a trademark (INPI, EUIPO, classes 9 and
  42) and as a domain name.
- **Code license.** AGPL-3.0 for the server and the apps: a hosted fork must publish its code.
  MIT and Apache 2.0 dependencies are compatible. LICENSE file and SPDX headers in every repo.
- **User photos.** Each user chooses the license of their photos (CC0, CC BY, CC BY-SA or all
  rights reserved). It only governs display and sharing. No user photo is used to train or
  evaluate the model.
- **GDPR.** A photo may contain faces and a position: keep the original with its EXIF private,
  strip EXIF from shared copies, keep the position optional, allow account export and deletion,
  and write a privacy policy. Hosting in the EU.
- **Sensitive species.** The BioCLIP 2 model card mentions the risk of use for poaching or
  trafficking: publicly blur the position (about 10 km grid) of threatened species, based on
  the IUCN status, and never expose precise coordinates through the public API.
- **Credits.** An "About and credits" page lists the models (with their citations), the
  datasets (GBIF, Wikidata, iNaturalist) and the photo authors.

## Repositories and conventions

| Repository                   | Content                                                                                                   | Publishes                                                                                         |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `dexterite-server`           | Fastify API, React webapp, shared `domain` package, migrations, OpenAPI spec                              | `alitschgy/dexterite` on Docker Hub, `openapi.json` with each release                             |
| `dexterite-inference`        | FastAPI inference service and import pipeline, in Python (`uv`)                                           | Reference bundles, then `alitschgy/dexterite-inference` on Docker Hub (phase 2)                   |
| `dexterite-mobile` (phase 3) | Flutter app, client generated from the `openapi.json` of a `dexterite-server` release                     | APK, F-Droid, Play Store                                                                          |
| `dexterite-deploy`           | `compose.yaml`, `compose.traefik.yaml`, `.env.example`, this document, installation and upgrade docs      | A release = a set of image versions tested together                                               |

- Each repository builds its own images: on a `vX.Y.Z` tag, GitHub Actions runs `docker buildx`
  (amd64 and arm64) and pushes the images to Docker Hub.
- `dexterite-deploy` builds nothing: it pins the image tags, and Renovate proposes upgrades.
- Contracts are versioned: the internal API between `app` and `inference` is prefixed
  (`/v1/identify`), and the public OpenAPI follows the semver of `dexterite-server`.
- Each repository has its own semantic versions and changelog.
- pnpm (not corepack), Node 24, `node:24-alpine`, strict TypeScript; Python 3.12, uv, ruff.
- Every new dependency, model and dataset gets a row in `docs/LICENSES-THIRD-PARTY.md` (name,
  version, license, URL). Anything with an NC or "research only" clause is rejected.
- No AI-derived observation is saved without user validation; `model_name` and `model_version`
  are logged.
- Work phase by phase: a plan before code for each phase, then tests (Vitest, pytest) before
  merging.

## Sources

Licenses checked on 2 December 2026. Re-read the model cards before every model update.

- [BioCLIP 2 model card](https://huggingface.co/imageomics/bioclip-2) and [BioCLIP 2 repository](https://github.com/Imageomics/bioclip-2)
- [TreeOfLife-200M dataset](https://huggingface.co/datasets/imageomics/TreeOfLife-200M)
- [iNaturalist developers page](https://www.inaturalist.org/pages/developers)
- [iNaturalist Licensed Observation Images on AWS](https://registry.opendata.aws/inaturalist-open-data)
- [Licenses on iNaturalist (CC BY-NC by default)](https://inaturalist.laji.fi/posts/48165-we-want-you-to-license-your-inaturalist-photos-before-april-15th)
- [GBIF Backbone Taxonomy archive](https://hosted-datasets.gbif.org/datasets/backbone/README.html) and [discussion of its CC BY 4.0 license](https://discourse.gbif.org/t/linking-to-the-gbif-backbone-taxonomy-under-an-incompatible-license/4084)
- [GBIF terms of use](https://www.gbif.org/terms)
- [Wikidata property P1843 (taxon common name)](https://www.wikidata.org/wiki/Property:P1843)
