# Contributing

Thank you for wanting to make this dataset better.

This repository is a snapshot of the files Movie Scene Map builds from Wikidata. The rows are not edited by hand, so a pull request that changes a CSV file or the GeoJSON cannot be merged: the next build would overwrite it.

## A place or a production is wrong or missing

Fix it at the source, and every project that reads Wikidata gets the fix, this one included:

1. Open the production's item on Wikidata (the `wikidata` column links it).
2. Add or correct its "filming location" (P915) statement, or for a video game, an anime or a manga its "narrative location" (P840), with a reference.
3. The next build of the site picks it up, and the next snapshot here carries it.

The steps in more detail: https://moviescenemap.com/missing/. The productions that cannot be placed yet are listed at https://moviescenemap.com/gaps/.

## Anything else

Open an issue: a column that is unclear, a file that does not load, a question about the licence. Please name the file and the row (the `qid` is enough).
