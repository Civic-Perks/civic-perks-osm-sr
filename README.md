# Suriname — OpenStreetMap places and cities

The named places and the cities of **Suriname** (SR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 7,330 places in 1 part(s) of this repository
- 685 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 106 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **13 towns** and 671 smaller settlements, 685 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Paramaribo | city | 5.8248 | -55.1704 |
| Albina | town | 5.4985 | -54.0575 |
| Apatou | town | 5.1554 | -54.3425 |
| Brokopondo | town | 5.0568 | -54.9767 |
| Groningen | town | 5.7934 | -55.4763 |
| Lelydorp | town | 5.6935 | -55.2139 |
| Maripasoula | town | 3.6420 | -54.0299 |
| Moengo | town | 5.6193 | -54.4012 |
| Nieuw Nickerie | town | 5.9421 | -56.9894 |
| Onverwacht | town | 5.5901 | -55.1936 |
| Orealla | town | 5.3128 | -57.3417 |
| Pokigron | town | 4.4911 | -55.3648 |
| Ricardo | town | 3.6482 | -54.0093 |
| Totness | town | 5.8771 | -56.3308 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
