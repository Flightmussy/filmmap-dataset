# Filming Locations of the World

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22000629.svg)](https://doi.org/10.5281/zenodo.22000629)

Where films and television series were actually shot, and where video games, anime and manga are set, as one open dataset: real places with coordinates, joined to the productions recorded at them.

This is the dataset behind **[Movie Scene Map](https://moviescenemap.com)** (called FilmMap until 1 September 2026), a free interactive map of every one of them.

**This repository is a snapshot: the files here are the release of 18 August 2026 (15,272 places across 161 countries, 12,762 productions).** The site rebuilds the same files with every release, and the atlas has grown since; the current files are always at the dataset page below, in the same columns.

- 🗺️ Interactive map: https://moviescenemap.com
- 📄 Dataset page and current downloads: https://moviescenemap.com/data/
- 🕳️ What is missing, and how to fix it on Wikidata: https://moviescenemap.com/gaps/
- 🤖 Live MCP server for AI agents: `https://moviescenemap.com/mcp` (Model Context Protocol, streamable HTTP, no key; tools: `where_was_it_filmed`, `what_was_filmed_here`, `search_locations`, `search_productions`, `locations_near`, `top_locations`, `list_countries`, `get_statistics`). The older `https://thefilmmap.com/mcp` keeps answering. Source: https://github.com/Flightmussy/filmmap-mcp

## Files

| File | Format | Contents |
|---|---|---|
| `filming-locations.geojson` | GeoJSON FeatureCollection | One Point feature per place, with all properties |
| `filming-locations.csv` | CSV (UTF-8, header row) | The same places, flat |
| `productions.csv` | CSV (UTF-8, header row) | One row per production, with the places it is attached to |

## Fields — `filming-locations`

| Field | Description |
|---|---|
| `qid` | Wikidata item ID (e.g. `Q10400`), the join key to the whole linked-data web |
| `name` | English name |
| `category`, `category_label` | `studio`, `castle`, `landmark`, `street`, `nature`, `city`, `region`, `fiction` |
| `resolution` | How precisely the pin locates a shoot: `exact`, `town`, `region` (a whole country or state, games only) or `fiction` (an invented place pinned on the real one it is based on) |
| `country`, `iso` | Country name and ISO 3166-1 alpha-2 code |
| `latitude`, `longitude` | WGS84 coordinates |
| `fame_rank`, `fame_tier` | Global rank and its band (`iconic`, `renowned`, `notable`, `deepcut`), driven by the most widely covered production made there rather than by the place itself |
| `productions` | Productions attached by a Wikidata statement |
| `wiki_productions` | Productions attached only by a place named in their English Wikipedia article, a separate, weaker stream, never merged into `productions` |
| `modelled_for`, `top_modelled` | Drawn works whose setting was modelled on this place, and the best known of them. Nothing was filmed at these and no story happens in them |
| `set_only` | `true` when every production here is *set* here rather than filmed here |
| `top_productions` | The best known productions at the place, semicolon separated |
| `description` | The place's own one-line Wikidata description |
| `wikipedia`, `wikidata`, `image`, `image_page`, `url` | Source links, the Commons photograph, and the place's page on moviescenemap.com |

## Fields — `productions`

| Field | Description |
|---|---|
| `qid`, `name`, `kind` | Wikidata item, title, and one of `film`, `tv`, `game`, `anime`, `manga` |
| `year`, `end_year`, `years` | Release year, the year a run ended, and the display form |
| `relation` | **`filmed at` or `set in`**, see the warning below. This column is the difference between a fact and a false claim |
| `source_work`, `source_work_wikipedia` | For an adaptation placed by its source novel's setting, the work that claim comes from |
| `series` | Film series or franchise |
| `sitelinks` | Wikipedia language editions covering the production, the fame proxy used throughout |
| `located_places`, `place_slugs` | Places attached by a Wikidata statement |
| `wiki_places`, `wiki_place_slugs` | Places attached only by the production's Wikipedia article |
| `wiki_evidence_url`, `wiki_evidence_source` | The article, and what exactly was read from it: a named section, or a setting category its editors filed it under |
| `countries_only` | Countries recorded for a production too coarsely to pin |
| `countries_only_per_wikipedia` | The same claim from the production's Wikipedia article (current downloads only; not in this snapshot) |
| `description`, `wikipedia`, `wikidata`, `url` | Source links and the production's page on moviescenemap.com |

## Three things to read before you use it

**Video games, anime and manga were filmed nowhere.** The games here, and every anime and manga beside them, are placed by [narrative location (P840)](https://www.wikidata.org/wiki/Property:P840), where the story is set, while every film and series is placed by [filming location (P915)](https://www.wikidata.org/wiki/Property:P915). Every row carries that distinction in its `kind` and `relation` columns. Anything that reprints this data without keeping them apart publishes a false claim.

**A place is not a scene.** P915 records that a production filmed at a place and stops there. Which scene was shot where is not in the data, so it is not in these files, and it must not be inferred from them. In the same spirit, some productions are recorded only at country level: they appear with their countries and no coordinates, because that is genuinely all that is known.

**Two kinds of evidence, in separate columns.** Most production-place links are Wikidata statements. Some are places named in the production's English Wikipedia *Filming* section, where the prose knows more than the statements do; those ship in their own columns and are never merged into the statement columns. Anything that reprints this data has to keep that separation or it upgrades a sentence into a database record.

## Provenance and method

Built from **[Wikidata](https://www.wikidata.org)** (CC0), deterministically: no listicles are scraped and nothing is generated. Every pin traces to a statement or to a named Wikipedia section, and every card on the site links back to the item it came from, so a correction made on Wikidata lands here on the next rebuild. Claims the atlas refuses are refused by name, with the reason printed on the production's page, and the site's changelog records every such change.

Coverage is uneven and the site says so rather than hiding it: the productions that cannot be placed at all are published as a work list at [moviescenemap.com/gaps/](https://moviescenemap.com/gaps/), split by whether the Wikipedia article already names the place (a one minute Wikidata edit) or whether only a country is recorded.

## Mirrors

- GitHub (this repository, the uncompressed GeoJSON included): https://github.com/Flightmussy/filmmap-dataset
- Hugging Face: https://huggingface.co/datasets/Flightmussy/filming-locations-of-the-world (the GeoJSON is gzipped there)
- Kaggle: https://www.kaggle.com/datasets/flightmussy/filming-locations-of-the-world
- **Citable DOI (Zenodo): [10.5281/zenodo.22000628](https://doi.org/10.5281/zenodo.22000628)** (resolves to the latest version)
- Live MCP server over the same data, no key: https://moviescenemap.com/mcp ([source](https://github.com/Flightmussy/filmmap-mcp))

## Licence

The factual records here are **CC0 1.0** and the arrangement adds no claim on top. Photographs live on Wikimedia Commons under their own terms and are linked, not bundled. A credit is welcome and not required.

One thing is deliberately **not** in these files: the sentences the site quotes to say what was shot at a place. They are verbatim English Wikipedia, which is CC BY-SA 4.0, and bundling share-alike text into a download offered as CC0 would make that offer false. They stay on the pages, in quotation marks, each linked to its article, where the licence they arrive under can be honoured.

## Releases

- **v1.0.0** (2026-08-18), first published release: 15,272 places across 161 countries, 12,762 productions. 9,180 films and series, 1,870 video games, and every anime and manga beside them. The site was FilmMap at thefilmmap.com then; it is Movie Scene Map at moviescenemap.com since 1 September 2026, and every old link redirects.
