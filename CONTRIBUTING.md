# Contributing boundary data

Thanks for helping to improve OpenSAK's offline location data! This page
explains how to submit state and county borders for a country, what the
automatic check looks for, and how review works.

Found a wrong or missing border but don't have better data? Please open an
issue in the [main repository](https://github.com/OpenSAK-Org/OpenSAK/issues)
instead.

## Before you start

- **Comment on an issue first**, in the main repository, so two people don't
  prepare the same country. The overview is
  [#968](https://github.com/OpenSAK-Org/OpenSAK/issues/968).
- **Can the country be built from OpenStreetMap?** Then you may not need to
  submit any polygons: an entry in
  [`osm_countries.toml`](https://github.com/OpenSAK-Org/OpenSAK/blob/beta/tools/boundaries/osm_countries.toml)
  in the main repository is enough, and the borders can be refreshed at any
  time. Submit files here for other data, or if you have already prepared them.
- **A mistake in OpenStreetMap** is best corrected in OpenStreetMap itself.

## Where the files go

One folder per country, named after its three-letter
[ISO 3166-1 code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) in lower
case:

```
reverse-geocoding/sources/
└── nor/
    ├── SOURCE.md                   ← where the data comes from (required)
    ├── states/
    │   └── nor.geojson
    └── counties/
        └── nor_all_nor.geojson
```

You can submit states, counties or both. "State" and "county" mean the two
levels that geocaching.com and Project-GC show for the country, whatever they
are called there.

**Your files replace the existing data for that country and level completely.**
Please include every state or county, not only the corrected ones.

## Format

Submit each level either as GeoJSON or as GSAK `.txt` files, not both.

### GeoJSON

One `FeatureCollection` per file, named `states/<iso3>.geojson` or
`counties/<iso3>_all_<iso3>.geojson`. Counties may be split into several files,
`counties/<iso3>_<part>.geojson`, with only unaccented letters, digits and
single underscores in `<part>`.

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "layer": "state",
        "name": "Trøndelag",
        "parent": "nor",
        "source": "Kartverket",
        "licence": "CC BY 4.0"
      },
      "geometry": { "type": "MultiPolygon", "coordinates": [] }
    }
  ]
}
```

| Property | Value |
|---|---|
| `layer` | `state` or `county` |
| `name` | the region's name, see [Names](#names) |
| `parent` | the country code, as in the folder name |
| `source` | who made the data |
| `licence` | the licence of the data |

### GSAK `.txt` polygons

One file per region in `states/` or `counties/`. The file names don't matter;
the region's name comes from the `GsakName` line:

```
# GsakName=Isle of Wight
50.7671,-1.2976
50.7668,-1.2951
...
```

- One position per line, latitude first, separated by a comma, tab or space.
- Files with the same `GsakName`, such as a mainland and its islands, become
  one region.
- To split counties into several parts, use a folder for each:
  `counties/<part>/*.txt`.

### Names

- Use the names that geocaching.com and Project-GC show, because those are
  what users compare with.
- Write them with spaces and accents: `East Sussex`, not `East_Sussex`.

### Borders

- Coordinates are WGS 84 degrees, as a GPS shows them. In GeoJSON, longitude
  comes first.
- Submit the full resolution. States are simplified automatically, with
  neighbouring borders kept aligned.
- Neighbouring regions should share exactly the same border, without gaps or
  overlaps.
- A border may not cross itself, and a region that crosses 180° longitude must
  be split there.
- A file may have at most 100 MB.

## SOURCE.md

Every country folder needs a `SOURCE.md` that says where the data comes from:

```markdown
# Norway

- **Source:** Kartverket
- **Licence:** CC BY 4.0
- **Date:** 2024-01-01
- **Link:** https://www.kartverket.no/

States as of 1 January 2024. Converted from UTM coordinates to latitude and
longitude.
```

The `Source:` and `Licence:` lines are required for GSAK `.txt` files, because
they are copied into the data. Please include them for GeoJSON too.

## Licence

The dataset is published under the
[Open Database License (ODbL) 1.0](LICENSE). By opening a pull request you
confirm that

- you are allowed to share the data, and it may be published under the ODbL,
- `SOURCE.md` names **every** source the borders were made from, and
- you agree that your own work on it is published under the ODbL.

OpenStreetMap data is under the ODbL already. For any other licence, a
maintainer checks whether it fits and what attribution it needs. Matching the
*names* used by another service is fine; borders copied from one need its
permission.

## Submitting

1. Fork this repository and create a branch.
2. Add your files, and [check them](#checking-your-files) if you can.
3. Open a pull request against `main`, with one country per pull request.

Not used to git? On the GitHub website, you can use **Add file → Upload files**
in your fork, for files up to 25 MB. You can also attach a zip file to the
issue, and someone else can open the pull request for you.

### Checking your files

The check comes from the main repository and needs Python 3.11 or newer:

```
git clone --branch beta https://github.com/OpenSAK-Org/OpenSAK
cd OpenSAK
pip install -e .
python tools/boundaries/pack_format.py PATH/TO/OpenSAK-Data/reverse-geocoding/sources
```

It lists every problem with the file and region it is in. Warnings are only
hints.

## What happens next

1. A maintainer reviews every pull request by hand: the source and licence, the
   names, and the borders on a map.
2. After the merge, the data becomes part of the next dataset release. A
   maintainer builds and publishes it, and adds the source to
   [`ATTRIBUTION.md`](reverse-geocoding/ATTRIBUTION.md).
3. OpenSAK users get it through **Check for boundary data updates**. Locations
   already stored in their databases stay as they are until they choose
   **Update waypoint locations…**. Only caches with a missing country, state or
   county are looked up again by themselves, after the next GPX import.
