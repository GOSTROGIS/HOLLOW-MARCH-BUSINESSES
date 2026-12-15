# Businesses funnel — plan and inventory

Trade points for the Hollow March overworld, extracted from the
private BUSLOC business-location programme and anonymized to
in-world trade type plus local-metre coordinates (x east, y north
of each region origin, quantized 1 m; equirectangular about the
origin, identical to the overworld skeleton and utilities funnel).

## Source and anonymization

- BUSLOC1 (BC), BUSLOC4 (YT), BUSLOC5 (AK, WA, OR, ID),
  BUSLOC6 + BUSLOC7 (CA), BUSLOC8 (NV, UT): every shard of those
  jurisdictions scanned, points filtered to each region bbox.
- Records scanned: 3,569,225; in-bbox: 92,692; cross-jurisdiction duplicates removed: 15; marked closed and excluded: 0.
- Underlying sources as recorded per record: overture-2026-11-18.0 (91,769), alltheplaces-2026-11-14 (2,916), openstreetmap-2026-12-08 (7,602), openstreetmap-2026-12-15 (673).
- Names, brands, addresses, localities, postcodes, phone, website,
  email, opening hours and source ids are dropped in the extractor,
  before anything is written. Public points are `{t, p:[x,y]}` only.
- Overture Places is ODbL (attribution: Overture Maps Foundation
  and its providers); OpenStreetMap is ODbL ((c) OpenStreetMap
  contributors). AllThePlaces records carry their source label in
  the private programme. Only anonymized trade points are republished.

## Byte budget and thinning

Budget: 400,000 bytes per region file. Coordinates are integer
metres. Where a dense urban region exceeds the budget, points are
thinned on a square grid (cell size stated per region below): at
most one point per trade per cell, rarer trades kept first so trade
diversity survives. Thinning is deterministic.

## Inventory

| region | bbox (S,W,N,E) | points before thin | published | bytes | thin cell | trades |
|---|---|---:|---:|---:|---:|---:|
| anchor-field | 47.2,-122.55,47.32,-122.35 | 15,200 | 11,378 | 367,327 | 20 | 19 |
| blind-serai | 40.45,-119.55,40.95,-118.7 | 345 | 345 | 11,254 | — | 13 |
| cairnmarket | 63.95,-139.65,64.18,-139.2 | 220 | 220 | 6,876 | — | 18 |
| cinderward | 48.95,-117.9,49.42,-117.45 | 1,663 | 1,663 | 54,078 | — | 19 |
| court-common | 51.45,-121.85,51.98,-120.95 | 642 | 642 | 20,478 | — | 19 |
| dunmire-ferry | 46.55,-124.1,46.8,-123.7 | 510 | 510 | 16,444 | — | 19 |
| ebb-strand | 59.55,-152.0,59.85,-151.2 | 1,233 | 1,233 | 38,349 | — | 19 |
| far-mile | 50.65,-121.75,51.2,-121.1 | 388 | 388 | 12,717 | — | 19 |
| gloamharbor | 46.09,-124.06,46.32,-123.69 | 1,981 | 1,981 | 62,783 | — | 19 |
| hollow-abbey | 44.98,-122.9,45.14,-122.66 | 1,409 | 1,409 | 45,039 | — | 19 |
| howe-sound | 49.615,-123.32,49.805,-123.03 | 1,598 | 1,598 | 49,036 | — | 19 |
| innermost-village | 47.85,-124.7,48.1,-124.25 | 508 | 508 | 16,116 | — | 18 |
| last-bed | 49.2,-121.95,49.45,-121.35 | 1,108 | 1,108 | 35,929 | — | 19 |
| mirror-salt | 40.6,-114.2,40.9,-113.75 | 325 | 325 | 10,485 | — | 18 |
| ninth-mile | 49.45,-121.65,49.95,-121.25 | 196 | 196 | 6,434 | — | 12 |
| pale-measure | 40.68,-112.0,40.84,-111.78 | 28,820 | 12,156 | 395,636 | 189 | 19 |
| rime-lantern | 58.2,-134.85,58.45,-134.2 | 2,235 | 2,235 | 71,519 | — | 19 |
| rushlight-fen | 48.99,-123.24,49.17,-122.98 | 6,026 | 6,026 | 194,867 | — | 19 |
| salt-watch | 41.65,-114.9,42.45,-114.4 | 113 | 113 | 3,687 | — | 14 |
| sluice-chapel | 47.625,-122.455,47.715,-122.285 | 22,028 | 11,837 | 377,379 | 58 | 19 |
| smothered-kiln | 55.25,-130.05,55.65,-129.3 | 14 | 14 | 564 | — | 1 |
| unclaimed-fields | 37.85,-119.35,38.35,-118.9 | 409 | 409 | 14,072 | — | 19 |
| washhouse-row | 49.255,-122.96,49.345,-122.77 | 5,872 | 5,872 | 192,446 | — | 19 |
| white-meridian | 37.6,-118.25,38.5,-117.05 | 342 | 342 | 11,290 | — | 16 |
| white-wells | 36.55,-116.95,37.05,-116.3 | 165 | 165 | 5,735 | — | 17 |

Totals: 93,350 points before thinning, 62,673 published, 2,020,540 bytes of region data.

Trade mix (published):

scribe 8,311, market 7,818, guildhall 6,135, theatre 5,342, smith 5,233, eatery 5,003, healer 4,788, bathhouse 4,522, wainwright 3,535, other 2,615, inn 1,626, warehouse 1,589, temple 1,461, tavern 1,317, mill 1,288, stable 850, bakery 651, apothecary 502, mourner 87.

## Gaps and gap-fill

Thin regions (under ~350 BUSLOC points, or few trades) were
checked against OpenStreetMap POIs (named amenity/shop/tourism/
office/craft/healthcare/leisure) via Overpass. New records were
written back as full records into the matching private BUSLOC
repo (new shard + index update, provenance
`openstreetmap-2026-12-15`, ODbL) and merged here anonymized,
deduped against BUSLOC points within 60 m of the same trade.
Large-polygon POIs (mostly nature reserves) whose centre falls
outside the region bbox are written to BUSLOC but not published
here, so every published point lies inside its region.

| region | OSM POIs found | already in BUSLOC (dup) | centre outside bbox | added |
|---|---:|---:|---:|---:|
| blind-serai | 199 | 49 | 4 | 146 |
| cairnmarket | 85 | 65 | 0 | 20 |
| dunmire-ferry | 178 | 100 | 2 | 76 |
| far-mile | 139 | 88 | 3 | 48 |
| innermost-village | 217 | 113 | 4 | 100 |
| mirror-salt | 96 | 58 | 1 | 37 |
| ninth-mile | 109 | 54 | 0 | 55 |
| salt-watch | 43 | 28 | 1 | 14 |
| smothered-kiln | 5 | 1 | 3 | 1 |
| unclaimed-fields | 223 | 117 | 7 | 99 |
| white-meridian | 155 | 93 | 0 | 62 |
| white-wells | 59 | 42 | 2 | 15 |

Full records written back to the private BUSLOC repos:
700 net-new OSM records — BUSLOC1 (BC) 108, BUSLOC4 (YT) 20,
BUSLOC5 (WA 182, ID 7, AK 2) 191, BUSLOC6 (CA) 47,
BUSLOC7 (CA part 2) 61, BUSLOC8 (NV 256, UT 17) 273 — each as a
new shard with index and funnel-catalogue counts updated and
read back from origin. Four large-polygon records whose centres
lie across a border were moved to their correct jurisdiction
(2 AK, 2 CA) after reverse-geocode verification.

Known thin ground remains where the real place is near-empty
(smothered-kiln is a ghost-town fjord; desert regions are
genuinely sparse). Those points are the honest skeleton;
in-world settlement there is authored, not extracted.
Some source records carry a wrong province/state assignment;
bbox filtering, not the assignment, decides inclusion, so
misassigned records outside every region are simply not used.
Records with no source category stay trade `other`.

## Repurposing

Trades are the economy and quest skeleton of each settlement:

- **Shops and services**: market, bakery, smith, apothecary and
  stable points are shopfronts with trade-appropriate stock;
  inn and tavern points are rest, rumour and hireling boards;
  healer points mend wounds and sell cures; bathhouse points
  wash off road-wear and worse; wainwright points repair carts
  and mounts and sell fuel for the road.
- **Quest-givers**: guildhall (schools, halls, civic houses) and
  temple points anchor faction and civic quests; mourner points
  anchor death, inheritance and haunting quests; scribe points
  anchor contracts, debts, deeds and forgery; warehouse points
  anchor escort, theft and smuggling work; mill points anchor
  production, sabotage and supply quests; theatre points anchor
  performance, gambling and crowd scenes.
- **Economy**: point density by trade is the settlement's real
  economic shape — a mill-and-warehouse town prices differently
  from an inn-and-tavern crossroads. Trade mix per region feeds
  shop stock tables, price modifiers and which factions hold
  leverage there (smiths and mills for industry factions,
  temples and mourners for death/faith factions, scribes and
  warehouses for merchant factions, healers and apothecaries
  for hospice factions).
- **Faction hooks**: each faction's home region trades suggest
  its recruiting ground and its rivals' pressure points; a
  region with no healer is a place where the hospice faction
  can be founded, a region thick with taverns is where
  rumour factions already drink.

Rendering note: load a region file with its skeleton in the
lazy streamer, never at world zoom — same rule as utilities.
