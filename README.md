# Yolda

Yolda is an interactive model of public transport in Azerbaijan over the course of a day. Vehicle positions and most service intervals are estimated. It is not live GPS tracking or a journey planner.

[Open Yolda](https://airshipster.github.io/yolda/) · [Transport diagram](https://airshipster.github.io/yolda/scheme/) · [Sources and attribution](SOURCES.md) · [Rights and reuse](RIGHTS.md)

The dataset was compiled on **9 November 2026**. Its sources have different publication dates and may be incomplete or out of date. Routes serving different days are combined into one model day; available day-of-service information is retained in the data.

## Coverage and limitations

- **Baku and Absheron:** AYNA route geometry used in Ismat Samadov's research GTFS model; most headways are estimates. Operator names were cross-checked against AYNA data from 8 November 2026.
- **Ganja:** 22 routes. Route 4 uses OpenStreetMap geometry; the other 21 routes and stops use CityCard data. Stop order and headways are approximate. CityCard's reuse conditions have not been independently established.
- **Nakhchivan:** routes 1 and 3 use OpenStreetMap geometry. Some stops are unconfirmed and the current network may differ.
- **Intercity buses:** 22 directions from a Baku bus terminal snapshot and 42 regional directions from AYNA tender conditions. Tender documents do not confirm that services are currently operating. Paths and intermediate times are approximate.
- **Metro, funicular and rail:** OpenStreetMap geometry and selected published railway departures. Commuter headways and intermediate positions are modelled; rail coverage is incomplete.

The city selector includes places with mapped services, including intercity routes. This does not imply that local bus coverage is complete.

MapLibre GL JS 5.24.0 is served from this site under the BSD 3-Clause license; its notice is preserved in [THIRD_PARTY_LICENSES/maplibre-gl-BSD-3-Clause.txt](THIRD_PARTY_LICENSES/maplibre-gl-BSD-3-Clause.txt). The transit player is adapted from Aaron Becker's transit-reels project. Its MIT license text is preserved at [THIRD_PARTY_LICENSES/transit-reels-MIT.txt](THIRD_PARTY_LICENSES/transit-reels-MIT.txt). Earlier public revisions carried that MIT notice at the repository root; this notice does not revoke permissions already granted for those versions. Read [LICENSE](LICENSE) and [RIGHTS.md](RIGHTS.md) for the current rights notice and its limits.

Maps use OpenStreetMap data, OpenFreeMap and OpenMapTiles; other source terms may also apply. The favicon uses the [GitHub Octicons mark](https://github.com/primer/octicons/blob/main/icons/mark-github-24.svg) under the [MIT license](OCTICONS-LICENSE).
