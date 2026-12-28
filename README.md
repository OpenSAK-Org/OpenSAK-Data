# OpenSAK-Data

Data repository for [OpenSAK](https://github.com/OpenSAK-Org/opensak) —
hosts datasets the app consumes via GitHub Releases. **No application
code lives here**. The finished datasets ship as flat
[Release assets](https://github.com/OpenSAK-Org/OpenSAK-Data/releases); only
the source files that contributors submit are committed to the repository.

## Datasets

- [`reverse-geocoding/`](./reverse-geocoding) — offline country/state/county
  boundary data for OpenSAK's reverse-geocoding engine.

More datasets (e.g. maps, altimetry) may be added here later, each in its
own top-level folder with its own README and attribution notes.

## License

Data in this repository is published under the **Open Database License
(ODbL) v1.0** — see [`LICENSE`](./LICENSE). Provenance and attribution
requirements are documented per dataset (see each dataset's own
`ATTRIBUTION.md`, e.g. [`reverse-geocoding/ATTRIBUTION.md`](./reverse-geocoding/ATTRIBUTION.md)).

## Issues & contributions

To submit boundary data for a country, see [CONTRIBUTING.md](./CONTRIBUTING.md).

For issues, please use the main repository's issue tracker:
[github.com/OpenSAK-Org/opensak/issues](https://github.com/OpenSAK-Org/opensak/issues).
