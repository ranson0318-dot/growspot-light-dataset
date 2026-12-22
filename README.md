# GrowSpot light datasets

Six open datasets about indoor light for houseplants, mirrored from [growspotapp.com/data/](https://growspotapp.com/data/). Each file is released under Creative Commons Attribution 4.0, so you can reprint it or build on it, commercially or not, as long as the attribution line travels with the file.

This repository is a mirror. The dataset pages on growspotapp.com are the canonical home, the DOIs point at the newest version, and corrections go in there first.

| File | Rows | Snapshot | Dataset page | DOI |
|---|---|---|---|---|
| [`indoor-light-measurements.csv`](data/indoor-light-measurements.csv) · [`.json`](data/indoor-light-measurements.json) | 4 rows summarising 159 readings | 2026-10-03 | [growspotapp.com/data/indoor-light-measurements/](https://growspotapp.com/data/indoor-light-measurements/) | [10.5281/zenodo.22023336](https://doi.org/10.5281/zenodo.22023336) |
| [`species-light-levels.csv`](data/species-light-levels.csv) · [`.json`](data/species-light-levels.json) | one row per species | 2026-12-22 | [growspotapp.com/data/species-light-levels/](https://growspotapp.com/data/species-light-levels/) | [10.5281/zenodo.22023336](https://doi.org/10.5281/zenodo.22023336) |
| [`published-light-figures.csv`](data/published-light-figures.csv) · [`.json`](data/published-light-figures.json) | 1,465 rows | last changed 2026-12-11 | [growspotapp.com/data/published-light-figures/](https://growspotapp.com/data/published-light-figures/) | [10.5281/zenodo.22172762](https://doi.org/10.5281/zenodo.22172762) |
| [`winter-window-light-index.csv`](data/winter-window-light-index.csv) · [`.json`](data/winter-window-light-index.json) | 50 rows | last changed 2026-10-15 | [growspotapp.com/data/winter-window-light-index/](https://growspotapp.com/data/winter-window-light-index/) | no DOI yet |
| [`houseplants-in-too-little-light.csv`](data/houseplants-in-too-little-light.csv) · [`.json`](data/houseplants-in-too-little-light.json) | 6 rows | 2026-12-22 | [growspotapp.com/data/houseplants-in-too-little-light/](https://growspotapp.com/data/houseplants-in-too-little-light/) | no DOI yet |
| [`window-light-by-distance.csv`](data/window-light-by-distance.csv) · [`.json`](data/window-light-by-distance.json) | 7 rows summarising 720 readings | 2026-12-22 | [growspotapp.com/data/window-light-by-distance/](https://growspotapp.com/data/window-light-by-distance/) | no DOI yet |

Every CSV starts with a comment line that repeats its snapshot date, licence and attribution, so the provenance stays with the file when it is copied on its own.

## The datasets

### Indoor light measurements

What a light meter reads at real spots in real homes. Aggregates only: per-band and per-environment quantiles, never a single household's raw readings. Since 2026-10-03 only real measurements count (a phone's light sensor, white paper over a phone camera, or a separate meter); deposits made before that date, including the Zenodo record behind the DOI, also counted the app's own light estimates and camera readings taken without paper.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/indoor-light-measurements/

### Species light levels

The light tier for every species in the GrowSpot care library, one row per species, with the lux boundary between one tier and the next written down rather than implied.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/species-light-levels/

### What the published sources say about indoor light

Every figure and statement about houseplant light we read while writing the guides, transcribed one at a time with units left exactly as each source writes them. Two rows that contradict each other both stay.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/published-light-figures/

### Winter Window Light Index

December sunlight, daylight on the shortest day and the drop since September for the 50 most populous U.S. cities, built from public NASA POWER and U.S. Census data with every input in the file.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/winter-window-light-index/

### Houseplants in too little light

How often an indoor plant's spot, measured with a phone in daylight, came out too dim for that kind of plant: all plants together, then split by how much light a plant needs, with a comparison row for spots whose light was only estimated and one for the readings left out. Balconies, outdoor spots and spots under a grow light are left out, and so are readings taken before the app knew the weather there; the first snapshot (2026-12-19) still counted all of these. Aggregates only; no location is used.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/houseplants-in-too-little-light/

### Window light by distance

Daylight readings taken with a phone at indoor spots, grouped by how far the spot was from the window, from the glass to five metres back: the median and the middle half at each distance, with counts of spots, people and readings. Readings taken before the app knew the local weather are left out; the first snapshot (2026-12-19) still counted them. Aggregates only; no location is used.

Notes on what the file does not cover, and the column glossary, live on the dataset page: https://growspotapp.com/data/window-light-by-distance/

## One caveat before reusing the published-figures file

The compilation is ours to license. The quoted sentences in it are not: each remains the property of the publisher named in its row, so keep the `source_url` column with the file when you redistribute it.

## Citation

```
GrowSpot (2026). Indoor light datasets for houseplants. growspotapp.com/data/
  Indoor light measurements: https://doi.org/10.5281/zenodo.22023336
  Species light levels: https://doi.org/10.5281/zenodo.22023336
  What the published sources say about indoor light: https://doi.org/10.5281/zenodo.22172762
  Winter Window Light Index: https://growspotapp.com/data/winter-window-light-index/
  Houseplants in too little light: https://growspotapp.com/data/houseplants-in-too-little-light/
  Window light by distance: https://growspotapp.com/data/window-light-by-distance/
```

A machine-readable version is in [CITATION.cff](CITATION.cff).

## Corrections

If a row looks wrong or a column is missing something you needed, open an issue here or write to hello@growspotpartners.com. Corrections go into the next snapshot and the DOI keeps pointing at the newest one.

If you would rather have an answer for one spot than a file to analyse, the [free spot checker](https://growspotapp.com/spot-checker/) runs in the browser.

---

Mirror built 2026-12-22 from the live files at https://growspotapp.com/data/. Licence: [CC BY 4.0](LICENSE).
