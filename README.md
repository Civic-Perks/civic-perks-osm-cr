# Costa Rica — OpenStreetMap places and cities

The named places and the cities of **Costa Rica** (CR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 60,575 places in 6 part(s) of this repository
- 9,497 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **15 cities**, **69 towns** and 9,413 smaller settlements, 9,497 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Alajuela | city | 10.0165 | -84.2139 |
| Cartago | city | 9.8645 | -83.9207 |
| Guápiles | city | 10.2154 | -83.7914 |
| Heredia | city | 9.9984 | -84.1171 |
| Liberia | city | 10.6320 | -85.4393 |
| Limón | city | 9.9932 | -83.0298 |
| Neily | city | 8.6490 | -82.9439 |
| Nicoya | city | 10.1492 | -85.4531 |
| Puntarenas | city | 9.9773 | -84.8346 |
| Quesada | city | 10.3257 | -84.4300 |
| San Isidro de El General | city | 9.3706 | -83.7046 |
| San José | city | 9.9327 | -84.0797 |
| San Ramón | city | 10.0870 | -84.4701 |
| Turrialba | city | 9.9073 | -83.6826 |
| Upala | city | 10.9015 | -85.0176 |
| Alajuelita | town | 9.9027 | -84.1010 |
| Aserrí | town | 9.8645 | -84.0921 |
| Atenas | town | 9.9779 | -84.3804 |
| Bagaces | town | 10.5266 | -85.2548 |
| Barva | town | 10.0196 | -84.1257 |
| Bribrí | town | 9.6263 | -82.8525 |
| Buenos Aires | town | 9.1728 | -83.3311 |
| Carmona | town | 9.9937 | -85.2520 |
| Catedral | town | 9.9326 | -84.0778 |
| Cañas | town | 10.4296 | -85.0933 |
| Colón | town | 9.9157 | -84.2425 |
| Curridabat | town | 9.9143 | -84.0363 |
| Desamparados | town | 9.8974 | -84.0661 |
| El Tejar | town | 9.8440 | -83.9369 |
| Escazú | town | 9.9195 | -84.1400 |
| Esparza | town | 9.9918 | -84.6659 |
| Filadelfia | town | 10.4454 | -85.5526 |
| Golfito | town | 8.6395 | -83.1692 |
| Grecia | town | 10.0730 | -84.3119 |
| Guadalupe | town | 9.9465 | -84.0535 |
| Guácimo | town | 10.2106 | -83.6851 |
| Hojancha | town | 10.0571 | -85.4182 |
| Jacó | town | 9.6156 | -84.6281 |
| Juan Viñas | town | 9.8945 | -83.7455 |
| La Cruz | town | 11.0721 | -85.6306 |
| Las Juntas | town | 10.2807 | -84.9597 |
| Los Chiles | town | 11.0335 | -84.7153 |
| Matina | town | 10.0769 | -83.2905 |
| Miramar | town | 10.0920 | -84.7306 |
| Naranjo | town | 10.0982 | -84.3791 |
| Orotina | town | 9.9119 | -84.5237 |
| Pacayas | town | 9.9158 | -83.8093 |
| Palmares | town | 10.0565 | -84.4330 |
| Paraíso | town | 9.8384 | -83.8663 |
| Parrita | town | 9.5217 | -84.3220 |
| Puerto Cortés | town | 8.9648 | -83.5243 |
| Puerto Jiménez | town | 8.5354 | -83.3061 |
| Puerto Viejo | town | 10.4541 | -84.0083 |
| Quepos | town | 9.4321 | -84.1625 |
| Río Cuarto | town | 10.3444 | -84.2155 |
| San Antonio | town | 9.9795 | -84.1852 |
| San Ignacio | town | 9.7972 | -84.1624 |
| San Isidro | town | 10.0171 | -84.0559 |
| San Joaquín | town | 10.0029 | -84.1534 |
| San Juan | town | 9.9617 | -84.0814 |

The other 24 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
