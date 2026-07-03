# Attribution — reverse-geocoding boundary dataset

This dataset is used by [OpenSAK](https://github.com/OpenSAK-Org/opensak)
for fully offline country/state/county reverse geocoding (see
[`docs/reverse-geocoding-data.md`](https://github.com/OpenSAK-Org/opensak/blob/main/docs/reverse-geocoding-data.md)
and [`architecture/reverse-geocoding.md`](https://github.com/OpenSAK-Org/opensak/blob/main/architecture/reverse-geocoding.md)
in the main repository for the technical contract).

## Data provenance

The boundary polygons originate from `bb.db3`, kindly shared by **Mike
Wood** (GSAK custodian, *lignumaqua*) with the OpenSAK project. They are
processed into this dataset's release assets (`boundaries.db`,
per-country GeoJSON packs, `manifest.json`) by OpenSAK's own pipeline,
[`tools/boundaries/gsak_to_opensak.py`](https://github.com/OpenSAK-Org/opensak/blob/main/tools/boundaries/gsak_to_opensak.py).

## License

This dataset is made available under the **Open Database License (ODbL)
v1.0** — see [`LICENSE`](../LICENSE) at the repository root, or the
canonical text at <https://opendatacommons.org/licenses/odbl/1-0/>.

In short, the ODbL means you are free to:
- **Share** — copy, distribute, and use the database
- **Create** — produce works from the database
- **Adapt** — modify, transform, and build upon the database

...as long as you:
- **Attribute** — credit the source when you publicly use the database or works produced from it
- **Share-Alike** — release any adapted version of the database under the same license
- **Keep open** — if you redistribute a restricted (e.g. DRM'd) version, also make an unrestricted version available

### Suggested attribution notice

If you redistribute this data, or a product built from it, the
following satisfies the ODbL's notice requirement:

> Contains boundary data from the [OpenSAK-Data](https://github.com/OpenSAK-Org/OpenSAK-Data)
> repository, made available under the Open Database License (ODbL).

## Questions

For anything related to how this data is consumed inside the app, see
the main [OpenSAK repository](https://github.com/OpenSAK-Org/opensak) —
this repository exists solely to host data as GitHub Release assets, it
does not contain application code.
