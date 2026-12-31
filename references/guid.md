# GUID Catalog

Mod-owned IDs stay inside `1500050000-1500059999`, registered to mrfixit and shared with [Super Specialists](https://github.com/peeweeh/anno-117-super-specialists). Check both catalogs before allocating a new one.

## Mod-owned

| GUID | What | Note |
| ---: | --- | --- |
| 1500050200 | Gracchi Treasury | 250,000 Denarii per use |
| 1500050201 | Treasury trigger | Grants the treasury once per save |
| 1500050202 | Warehouse Neighbourhood effect | Radius effect on residences |
| 1500050203 | Warehouse Neighbourhood buff | +1 Health, +1 Fire Safety |
| 1500050204 | Gracchi Materials Care Package | Replaces 1500050053, which used-up saves did not show again |
| 1500050205 | Materials trigger | Grants the materials chest once per save |
| 1500059940, 1500059941 | Materials chest name, description | |
| 1500059970, 1500059971 | Treasury name, description | |
| 1500059972 | Warehouse effect name | |

`1500050053` (old materials chest) and `1500050054` (its trigger) are retired Super Specialists IDs, so never reuse them. The mod checks for `1500050054` to detect old versions.

## Goods

- Denarii `1010017`
- Timber `2174`, Tiles `2176`, Concrete `2178`, Marble `2179`, Mosaics `2152`, Rope `2171`, Sails `2172`, Weapons `2173`, Armour `13810`, Wattle & Daub `2169`, Granite `31709`, Mud Bricks `151704`, Limestone Bricks `151705`

## Warehouses

| GUID | Asset | Level | Ramps, game to mod | Storage in tons, game to mod |
| --- | --- | ---: | --- | --- |
| 3310 | Warehouse Roman 01 | 1 | 2 to 6 | 0 to 50 |
| 3311 | Warehouse Roman 02 | 2 | 4 to 8 | 0 to 50 |
| 3312 | Warehouse Roman 03 | 3 | 6 to 12 | 0 to 50 |
| 3313 | Warehouse Roman 04 (deprecated name) | 3 | 6 to 12 | 0 to 50 |
| 7055 | Warehouse Roman Celtic 01 | 1 | 2 to 6 | 0 to 50 |
| 7056 | Warehouse Roman Celtic 02 | 2 | 4 to 8 | 0 to 50 |
| 7057 | Warehouse Roman Celtic 03 | 3 | 6 to 12 | 0 to 50 |
| 149842 | Warehouse Greco Roman 01 | 1 | 2 to 6 | 0 to 50 |
| 149848 | Warehouse Greco Roman 02 | 2 | 4 to 8 | 0 to 50 |
| 149849 | Warehouse Greco Roman 03 | 3 | 6 to 12 | 0 to 50 |
| 182646 | Warehouse Greco Roman Embankment 01 | 1 | 2 to 6 | 0 to 50 |
| 182647 | Warehouse Greco Roman Embankment 02 | 2 | 4 to 8 | 0 to 50 |
| 182648 | Warehouse Greco Roman Embankment 03 | 3 | 6 to 12 | 0 to 50 |
| 152969 | Granary Egyptian 01 | 1 | 2 to 6 | 100 to 150 |
| 153059 | Granary Egyptian 02 | 2 | 4 to 8 | 200 to 250 |
| 153060 | Granary Egyptian 03 | 3 | 6 to 12 | 300 to 350 |

- Level 1 has no ramp value of its own and inherits 2. Granary level 1 also inherits its 100t.
- Neighbourhood radius: 20 for warehouses. Granaries keep their own 15, 25, and 35.
- Trading posts and piers are not changed.

## Other base-game targets

| GUID | What |
| ---: | --- |
| 31046 | Asset pool of all 14 residences |
| 30929 | Player trading posts, where the materials are delivered |
| 82426 | Pax Amicitia research |
| 41350 | Anchor asset that new assets are inserted after |
