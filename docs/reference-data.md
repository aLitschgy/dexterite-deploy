# Reference data

The species, their common names and the credited datasets come from a **reference bundle**:
a folder with a `manifest.json` and gzipped CSV files (GBIF taxonomy, Wikidata names). The
server imports it in one transaction: on any error the database is left unchanged.

## Building a bundle

Bundles are built by [`dexterite-inference`](https://github.com/aLitschgy/dexterite-inference)
(Python, `uv`), from GBIF and Wikidata open data. Its README describes the import steps; in
short:

```sh
uv run dexterite import gbif
uv run dexterite import wikidata      # about an hour
uv run dexterite import names
uv run dexterite import occurrences
uv run dexterite export bundle        # data/bundle/<date>/
```

From phase 2, the bundle ships in the `alitschgy/dexterite-inference` image and the app
imports it by itself at startup when the database is empty or older: the steps below are
then only needed for a bundle you build yourself. Until then, import it by hand.

## Importing

Copy the bundle folder into `reference/`, next to `compose.yaml` (mounted read-only at
`/bundle` in the app), then:

```sh
docker compose exec app import-reference /bundle/2026-12-03
```

The import checks the manifest, then the SHA-256 and the header of every file. It can be
run again with a newer bundle: unchanged rows are kept, a species missing from the new bundle
is removed unless someone observed it, in which case it stays, marked inactive. Every import
is listed in **Administration · Reference data**.
