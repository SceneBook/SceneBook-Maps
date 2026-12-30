# SceneBook Maps

Free, machine-readable street maps and routing data for the European Netherlands and Belgium. No SceneBook installation or account is required. This repository distributes the OpenStreetMap-derived databases, not the SceneBook app or any production projects.

## Download

[All releases](https://github.com/SceneBook/SceneBook-Maps/releases) · [27 December 2026](https://github.com/SceneBook/SceneBook-Maps/releases/tag/maps-2026.12.27)

| OpenStreetMap snapshot (UTC) | Netherlands | Belgium | Verification |
| --- | --- | --- | --- |
| 2026-12-27 21:21:36 | [NL ZIP · 1.10 GB](https://github.com/SceneBook/SceneBook-Maps/releases/download/maps-2026.12.27/SceneBook-NL-maps-2026.12.27.zip) | [BE ZIP · 704 MB](https://github.com/SceneBook/SceneBook-Maps/releases/download/maps-2026.12.27/SceneBook-BE-maps-2026.12.27.zip) | [SHA-256](https://github.com/SceneBook/SceneBook-Maps/releases/download/maps-2026.12.27/SHA256SUMS.txt) |

Use the release matching your map or document. Choose the country ZIPs in **Assets**, not GitHub's automatically generated source archives. For cross-border routing, download both countries from the same release.

## Contents and reuse

Each ZIP expands into an NL or BE directory:

- `streets.mbtiles`: OpenStreetMap vector tiles in the Shortbread schema, built with Planetiler. Open with a compatible MBTiles reader and a Shortbread style.
- `coverage.geojson`: country boundary in longitude and latitude.
- `tiles/`: Valhalla 3.9.3 routing graph. Point the Valhalla tile directory at this folder. For both countries, combine the two tile trees, preserving paths. Overlapping tiles from the same release are identical.
- `source.json`: source date, extract digest, engine version and shared graph identifier.
- `LICENSE.txt` and `SHA256SUMS.txt`: attribution, license and per-file checksums.

Check the ZIPs against the release checksums before unpacking. On macOS, use `shasum -a 256` with the downloaded file name. These are dated planning data, not live navigation or traffic information.

## License and attribution

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Source extracts via [Geofabrik](https://download.geofabrik.de/europe.html). SceneBook transformed the data into vector tiles, country boundaries and routing tiles. These databases are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Retain the attribution and license notices and comply with the ODbL when reusing or distributing these data. See the [OpenStreetMap attribution guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines).
