# Filming Locations of the World

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22000628.svg)](https://doi.org/10.5281/zenodo.22000628)

Where films and television series were actually shot, and where video games, anime and manga are set, as one open dataset: real places with coordinates, joined to the productions recorded at them.

This is the dataset behind **[Movie Scene Map](https://moviescenemap.com)** (called FilmMap until 1 September 2026), a free interactive map of every one of them.

**This repository is a snapshot: the files here are the release of 13 December 2026 (40,786 places across 192 countries; 44,035 productions: 36,495 films, 4,585 series, 2,167 video games, 408 anime and 380 manga).** The site rebuilds the same files with every deploy, so the atlas moves on between snapshots; the current files are always at the dataset page below, in the same columns.

- 🗺️ Interactive map: https://moviescenemap.com
- 📄 Dataset page and current downloads: https://moviescenemap.com/data/
- 📊 Picked as [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-11-24)'s dataset for the week of 24 November 2026 (a Wikidata only cut: 20,283 links between 12,134 films and series and 7,128 places)
- 🕳️ What is missing, and how to fix it on Wikidata: https://moviescenemap.com/gaps/
- 🤖 Live MCP server for AI agents: `https://moviescenemap.com/mcp` (Model Context Protocol, streamable HTTP, no key; tools: `where_was_it_filmed`, `what_was_filmed_here`, `search_locations`, `search_productions`, `locations_near`, `top_locations`, `list_countries`, `get_statistics`). The older `https://thefilmmap.com/mcp` keeps answering. Source: https://github.com/Flightmussy/moviescenemap-mcp

## Files

| File | Format | Contents |
|---|---|---|
| `filming-locations.geojson` | GeoJSON FeatureCollection | One Point feature per place, with all properties |
| `filming-locations.csv` | CSV (UTF-8, header row) | The same places, flat |
| `productions.csv` | CSV (UTF-8, header row) | One row per production, with the places it is attached to |

A fourth file describes the three: `datapackage.json`, a [Frictionless Data Package](https://datapackage.org/) that gives every column of both tables its type and its meaning in a form a program can read.

Two more files are published live and are deliberately not in this repository: `atlas-compact.json`, the site's own columnar wire format that the MCP server reads (CC0, the same facts as the three files above in one document), and `paris-permit-pins.csv`, the pins built from the City of Paris filming permits, which Paris publishes under the ODbL and which therefore cannot be bundled into a CC0 snapshot.

<a name="fields--filming-locations"></a>

## Fields of `filming-locations`

| Field | Description |
|---|---|
| `qid` | Wikidata item ID (e.g. `Q10400`), the join key to the whole linked-data web |
| `name` | English name |
| `category`, `category_label` | `studio`, `landmark`, `castle`, `palace`, `nature`, `street`, `square`, `neighbourhood`, `city`, `town`, `country`, `region` (twelve kinds since v1.2.0; `fiction` is gone) |
| `resolution` | How precisely the pin locates a shoot: `exact`, `town` or `region`. A `region` row is a whole country, state or district (1,116 rows: 173 countries and 943 states, districts or other regions): its coordinates are the centre of the area and it stands for the area as a whole, never for an exact place |
| `country`, `iso` | Country name and ISO 3166-1 alpha-2 code |
| `latitude`, `longitude` | WGS84 coordinates |
| `fame_rank`, `fame_tier` | Global rank and its band (`iconic`, `renowned`, `deepcut`; three bands since v1.2.0), driven by the most widely covered production made there rather than by the place itself |
| `productions` | Productions attached by a Wikidata statement |
| `wiki_productions` | Productions attached only by a place named in their Wikipedia articles, in English and twenty-six other languages, or by a setting category Wikipedia files them under: a separate, weaker stream, never merged into `productions` |
| `modelled_for`, `top_modelled` | Drawn works whose setting was modelled on this place, and the best known of them. Nothing was filmed at these and no story happens in them |
| `set_only` | `true` when every production here is *set* here rather than filmed here |
| `top_productions` | The best known productions at the place, semicolon separated |
| `description` | The place's own one-line Wikidata description |
| `wikipedia`, `wikidata`, `image`, `image_page`, `url` | Source links, the Commons photograph, and the place's page on moviescenemap.com |
| `image_by`, `image_licence`, `image_licence_url` | The photographer or uploader credited on Wikimedia Commons, the photograph's licence and its deed. Most Commons licences make naming the author a condition of reusing the picture. Appended 2026-08-21; empty where the place has no photograph |
| `verified_productions`, `top_verified` | Productions a published source puts here (a national film archive, a city's filming permits, a named publication), and the best known of them. A third stream, never part of `productions` or `wiki_productions`. Appended 2026-09-23 |

<a name="fields--productions"></a>

## Fields of `productions`

| Field | Description |
|---|---|
| `qid`, `name`, `kind` | Wikidata item, title, and one of `film`, `tv`, `game`, `anime`, `manga` |
| `year`, `end_year`, `years` | Release year, the year a run ended, and the display form |
| `relation` | **`filmed at` or `set in`**, see the warning below. This column is the difference between a fact and a false claim. A third value, `set in, per its source work`, marks the 64 adaptations whose places come from the book they adapt (see `source_work`); a consumer filtering on `set in` alone does not see them, which is the intended default |
| `source_work`, `source_work_wikipedia` | For an adaptation placed by its source novel's setting, the work that claim comes from |
| `series` | Film series or franchise |
| `sitelinks` | Wikipedia language editions covering the production, the fame proxy used throughout |
| `located_places`, `place_slugs` | Places attached by a Wikidata statement |
| `wiki_places`, `wiki_place_slugs` | Places attached only by the production's Wikipedia article |
| `wiki_evidence_url`, `wiki_evidence_source` | The article, and what exactly was read from it: a named section, or a setting category its editors filed it under |
| `countries_only` | Countries recorded for a production too coarsely to pin. Since v1.2.0 a whole country, state or district is a place of its own (`resolution` is `region`) and the production is attached to it like to any other place, so this column is filled on 2 rows only |
| `countries_only_per_wikipedia` | The same claim from the production's Wikipedia article: countries and states it names as where the shoot went, with nothing finer inside them. Never merged into `countries_only`. Filled on 1 row since v1.2.0, for the same reason |
| `description`, `wikipedia`, `wikidata`, `url` | Source links and the production's page on moviescenemap.com (`url` is empty for productions below the page threshold: they are in the map and in this file, but have no page of their own) |
| `verified_places`, `verified_place_slugs`, `verified_source_urls` | The places a published source puts this production at, and for each, in the same order, the page that says so. No quotation: the words are the publisher's and this file is CC0. Appended 2026-09-23 |

## Three things to read before you use it

**Video games, anime and manga were filmed nowhere.** The games here, and every anime and manga beside them, are placed by [narrative location (P840)](https://www.wikidata.org/wiki/Property:P840), where the story is set, while every film and series is placed by [filming location (P915)](https://www.wikidata.org/wiki/Property:P915). Every row carries that distinction in its `kind` and `relation` columns. Anything that reprints this data without keeping them apart publishes a false claim.

**A place is not a scene.** P915 records that a production filmed at a place and stops there. Which scene was shot where is not in the data, so it is not in these files, and it must not be inferred from them. In the same spirit, some productions are recorded only as a country, a state or a district: they are attached to that area's own row, whose `resolution` is `region` and whose coordinates are its centre, because that is genuinely all that is known.

**Every kind of evidence in its own columns.** About a quarter of the links between a production and a place are Wikidata statements (32,609 in this snapshot). Most are places read from the production's own Wikipedia articles, in English and twenty-six other languages, or from the categories Wikipedia files a game, an anime or a manga under (102,116 links); those ship in their own columns (`wiki_place_slugs` on a production, `wiki_productions` on a place). The rest come from a published source, a city's filming permit or a national film archive, and carry its name (4,898 links: the Korean Film Archive, Elonet, the San Francisco and West Hollywood permits, Daejeon's provincial hall, a few publications and sentences of Wikipedia read one by one). None is ever merged into the statement columns. Anything that reprints this data has to keep that separation or it upgrades a sentence into a database record.

## Quick start

The files are plain CSV and GeoJSON, so nothing needs installing beyond what you already use. Places and productions join on the slug: the last part of a place's `url` is the slug that `place_slugs`, `wiki_place_slugs` and `verified_place_slugs` list on a production.

Python:

```python
import pandas as pd

base = "https://raw.githubusercontent.com/Flightmussy/filmmap-dataset/main/"
places = pd.read_csv(base + "filming-locations.csv")
productions = pd.read_csv(base + "productions.csv", low_memory=False)

# Films and series only: games, anime and manga are set at their places, not filmed there
filmed = productions[productions["relation"] == "filmed at"]

# The ten places with the most productions attached by a Wikidata statement
print(places.nlargest(10, "productions")[["name", "country", "productions"]])
```

R:

```r
library(readr)

base <- "https://raw.githubusercontent.com/Flightmussy/filmmap-dataset/main/"
places <- read_csv(paste0(base, "filming-locations.csv"))
productions <- read_csv(paste0(base, "productions.csv"))
```

DuckDB:

```sql
SELECT country, count(*) AS places
FROM 'https://raw.githubusercontent.com/Flightmussy/filmmap-dataset/main/filming-locations.csv'
WHERE resolution <> 'region'
GROUP BY country
ORDER BY places DESC
LIMIT 10;
```

## How to cite

Cite the DOI, which always resolves to the newest version: [10.5281/zenodo.22000628](https://doi.org/10.5281/zenodo.22000628). GitHub's "Cite this repository" button gives the same citation in APA and BibTeX from `CITATION.cff`.

> Mr. Flightmussy (2026). Filming Locations of the World (v1.2.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.22000628

```bibtex
@dataset{flightmussy_filming_locations_of_the_world,
  author    = {{Mr. Flightmussy}},
  title     = {Filming Locations of the World},
  year      = {2026},
  version   = {1.2.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22000628},
  url       = {https://doi.org/10.5281/zenodo.22000628}
}
```

To cite one exact snapshot, use that version's own DOI: v1.2.0 is [10.5281/zenodo.25450331](https://doi.org/10.5281/zenodo.25450331). The dataset has an entry on Wikidata: [Q141383049](https://www.wikidata.org/wiki/Q141383049).

## Where the data is used

- [TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-11-24), the weekly social data project, made a cut of it the dataset of the week of 24 November 2026. One of the pieces made from it is Georgios Karamanis's interactive [The center of film](https://karaman.is/2026/11-24-tidytuesday-2026-48/_filming_locations_scrolly.html).
- The Datasette plugin [datasette-import-from-url](https://github.com/datasette/datasette-import-from-url) uses these files as the examples in its instructions.

Have you built something with the data? Open an issue here and it will be listed.

## Provenance and method

Built from **[Wikidata](https://www.wikidata.org)** (CC0), deterministically: no listicles are scraped and nothing is generated. Every pin traces to a statement, to a named Wikipedia section or category, or to a published source named in the row, and every card on the site links back to the item it came from, so a correction made on Wikidata lands here on the next rebuild. The published sources are listed with their licences on the [dataset page](https://moviescenemap.com/data/): only the two public domain permit datasets (San Francisco, West Hollywood) and the three archives that allow any use (the Korean Film Archive, Elonet, Daejeon) reach these CC0 files; permits with conditions (Chicago, Buenos Aires, Montréal) stay on the site, and Paris's ODbL pins are a file of their own. Claims the atlas refuses are refused by name, with the reason printed on the production's page, and the site's changelog records every such change.

Coverage is uneven and the site says so rather than hiding it: the productions that cannot be placed at all are published as a work list at [moviescenemap.com/gaps/](https://moviescenemap.com/gaps/), split by whether the Wikipedia article already names the place (a one minute Wikidata edit) or whether only a country is recorded.

## Mirrors

- GitHub (this repository, the uncompressed GeoJSON included): https://github.com/Flightmussy/filmmap-dataset
- Hugging Face: https://huggingface.co/datasets/Flightmussy/filming-locations-of-the-world (the GeoJSON is gzipped there)
- Kaggle: https://www.kaggle.com/datasets/flightmussy/filming-locations-of-the-world
- **Citable DOI (Zenodo): [10.5281/zenodo.22000628](https://doi.org/10.5281/zenodo.22000628)** (resolves to the latest version)
- Live MCP server over the same data, no key: https://moviescenemap.com/mcp ([source](https://github.com/Flightmussy/moviescenemap-mcp))

## Licence

The factual records in the three data files (identifiers, names, categories, countries, coordinates, dates, links, counts and ranks) are dedicated to the public domain under **CC0 1.0**, and the arrangement adds no claim on top. To the extent possible under law, Mr. Flightmussy, the maker of Movie Scene Map, has waived all copyright and related or neighbouring rights to them: you can copy, change, distribute and use them, also commercially, without asking. The full legal text is in [LICENSE](LICENSE). Photographs live on Wikimedia Commons under their own terms and are linked, not bundled; they and the Wikipedia articles referenced by URL are not part of the dataset. A credit is welcome and not required.

One thing is deliberately **not** in these files: the sentences the site quotes to say what was shot at a place. They are verbatim English Wikipedia, which is CC BY-SA 4.0, and bundling share-alike text into a download offered as CC0 would make that offer false. They stay on the pages, in quotation marks, each linked to its article, where the licence they arrive under can be honoured.

## Releases

- **v1.2.0** (2026-12-13): 37,350 → 40,786 places across 192 countries (4,128 added, 692 removed), 37,259 → 44,035 productions (36,495 films, 4,585 series, 2,167 video games, 408 anime, 380 manga; 7,333 added, 557 removed). The same 28 and 26 columns in the same order as v1.1.0; three of them carry new values. `category` has twelve kinds (`palace`, `square`, `neighbourhood`, `town` and `country` are new, `fiction` is gone). `resolution` has three values: a whole country, state or district is now a row of its own with `resolution` `region` (1,116 rows: 173 countries and 943 other areas), and the productions recorded only at that level are attached to it, so `countries_only` is filled on 2 rows where it was filled on 5,049. `fame_tier` has three bands (`iconic`, `renowned`, `deepcut`). The three evidence streams: 32,609 Wikidata statement links, 102,116 links read from Wikipedia articles in twenty-seven languages or from setting categories, and 4,898 links from published sources (the Korean Film Archive 2,816, Elonet 1,663, the San Francisco and West Hollywood filming permits 264, Daejeon 7, publications and sentences of Wikipedia read one by one 148). 8,754 places carry a statement production, 29,771 only Wikipedia ones, 1,910 only a published source's, and 249 only works whose setting was modelled on them. `relation` has the value `set in, per its source work` on 64 rows.
- **v1.1.0** (2026-11-08): 15,272 → 37,350 places across 181 countries (22,821 added, 743 removed), 12,762 → 37,259 productions (30,703 films, 3,614 series, 2,164 video games, 398 anime, 380 manga). Nine columns appended since v1.0.0, never reordered: on places `image_by`, `image_licence`, `image_licence_url` (2026-08-21), `verified_productions`, `top_verified` (2026-09-23); on productions `countries_only_per_wikipedia`, `verified_places`, `verified_place_slugs`, `verified_source_urls` (2026-09-23). Three evidence streams now, each in its own columns: 22,110 Wikidata statement links, 90,965 links read from Wikipedia articles in twenty-seven languages or from setting categories, and 4,762 links from published sources (the Korean Film Archive 2,811, Elonet 1,652, the San Francisco and West Hollywood filming permits 265, Daejeon 7, a few publications). 7,492 places carry a statement production, 27,522 only Wikipedia ones, 1,881 only a published source's, and 344 only works whose setting was modelled on them. `relation` has a third value, `set in, per its source work`, on 58 rows. The site is Movie Scene Map at moviescenemap.com since 1 September 2026; the MCP endpoint moved with it.
- **v1.0.0** (2026-08-18), first published release: 15,272 places across 161 countries, 12,762 productions. 9,180 films and series, 1,870 video games, and every anime and manga beside them. The site was FilmMap at thefilmmap.com then; it is Movie Scene Map at moviescenemap.com since 1 September 2026, and every old link redirects.
