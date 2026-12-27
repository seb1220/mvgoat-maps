# mvgoat-maps

Offline city data for the MVGoat app: map, streets, transit lines, platforms and
station exits. The app downloads a city from the [releases](../../releases) of this
repository.

| City | Release |
|---|---|
| Frankfurt and Rhein-Main | [frankfurt-1](../../releases/tag/frankfurt-1) |

## Files

| File | Content |
|---|---|
| `map.pmtiles` | Vector map ([PMTiles](https://docs.protomaps.com/pmtiles/)), prepared from a [Protomaps](https://protomaps.com) build |
| `streets.bin.gz` | Walking and cycling network |
| `lines.json.gz` | Which line calls where, with tracks |
| `layout.json.gz` | Walking times inside stations |
| `exits.json.gz` | Station exits |

## Licence

Everything here is derived from OpenStreetMap and available under the
[Open Database License 1.0](LICENSE).

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

Stop numbers and names in Frankfurt that OpenStreetMap does not have come from the
stop list of the [RMV](https://www.rmv.de/s/de/rmv-open-data).
