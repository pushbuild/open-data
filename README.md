# Pushbuild open data

Free monthly snapshots of public datasets Pushbuild collects, as CSV files under 50 MB each. **Snapshot of 2026-12-02.** The same data, current and filterable, is available through the APIs linked below.

## Oil and gas wells

Oil and gas well records from 18 US state regulators, Alberta, British Columbia, Saskatchewan, the UK (NSTA), the Netherlands (NLOG), Norway (Sodir), Brazil (ANP) and Australia (NOPTA), in one schema: one CSV per US state, Canadian province or country. Columns: country, state, api (API number in the US; the regulator's well id elsewhere), well_name, operator, status, well_type, field, county, lat, lon, spud_date, completion_date, plugged_date, status_date, depth_ft, record_url.

Live API: [Oil and Gas Wells API](https://pushbuild.com/apis/oil-gas-wells.html)

Licence and credit: Public records of each regulator. Norway: NLOD 2.0; UK, Saskatchewan: Open Government Licence; Australia: CC BY 4.0; credit the regulator named in each file when you reuse it.

| file | rows |
|---|---|
| [ab-2.csv](oil-gas-wells/ab-2.csv) | 243,779 |
| [ab.csv](oil-gas-wells/ab.csv) | 297,411 |
| [ak.csv](oil-gas-wells/ak.csv) | 10,326 |
| [ar.csv](oil-gas-wells/ar.csv) | 38,245 |
| [au.csv](oil-gas-wells/au.csv) | 37,523 |
| [bc.csv](oil-gas-wells/bc.csv) | 34,521 |
| [br.csv](oil-gas-wells/br.csv) | 30,566 |
| [ca-2.csv](oil-gas-wells/ca-2.csv) | 26,126 |
| [ca.csv](oil-gas-wells/ca.csv) | 216,521 |
| [co.csv](oil-gas-wells/co.csv) | 124,478 |
| [fl.csv](oil-gas-wells/fl.csv) | 1,478 |
| [gb.csv](oil-gas-wells/gb.csv) | 15,531 |
| [il.csv](oil-gas-wells/il.csv) | 207,350 |
| [ks-2.csv](oil-gas-wells/ks-2.csv) | 191,639 |
| [ks-3.csv](oil-gas-wells/ks-3.csv) | 136,068 |
| [ks.csv](oil-gas-wells/ks.csv) | 192,146 |
| [ky.csv](oil-gas-wells/ky.csv) | 116,778 |
| [mi.csv](oil-gas-wells/mi.csv) | 92,587 |
| [mt.csv](oil-gas-wells/mt.csv) | 42,040 |
| [nd.csv](oil-gas-wells/nd.csv) | 44,112 |
| [nl.csv](oil-gas-wells/nl.csv) | 5,812 |
| [nm.csv](oil-gas-wells/nm.csv) | 142,592 |
| [no.csv](oil-gas-wells/no.csv) | 8,511 |
| [ny.csv](oil-gas-wells/ny.csv) | 47,509 |
| [oh.csv](oil-gas-wells/oh.csv) | 242,468 |
| [ok-2.csv](oil-gas-wells/ok-2.csv) | 192,532 |
| [ok-3.csv](oil-gas-wells/ok-3.csv) | 75,538 |
| [ok.csv](oil-gas-wells/ok.csv) | 189,593 |
| [pa.csv](oil-gas-wells/pa.csv) | 280,041 |
| [sk.csv](oil-gas-wells/sk.csv) | 150,624 |
| [tx-2.csv](oil-gas-wells/tx-2.csv) | 326,848 |
| [tx-3.csv](oil-gas-wells/tx-3.csv) | 323,530 |
| [tx-4.csv](oil-gas-wells/tx-4.csv) | 82,375 |
| [tx.csv](oil-gas-wells/tx.csv) | 331,726 |
| [ut.csv](oil-gas-wells/ut.csv) | 40,344 |
| [wv.csv](oil-gas-wells/wv.csv) | 154,309 |
| [wy.csv](oil-gas-wells/wy.csv) | 68,746 |

## Esports results

Professional CS2, Dota 2 and Valorant results: series and maps (Liquipedia), Valve Regional Standings matches and ranks (CS2), and Dota 2 professional matches and teams (OpenDota).

Licence and credit: Liquipedia-derived files (`*_liquipedia_*`, `*_maps`): CC BY-SA 3.0, credit Liquipedia and share alike. Valve VRS files: Valve's public standings repository. OpenDota files: OpenDota public API data.

| file | rows |
|---|---|
| [cs2_liquipedia_series.csv](esports/cs2_liquipedia_series.csv) | 8,515 |
| [cs2_maps.csv](esports/cs2_maps.csv) | 15,393 |
| [cs2_series.csv](esports/cs2_series.csv) | 36,511 |
| [cs2_vrs_matches.csv](esports/cs2_vrs_matches.csv) | 36,511 |
| [cs2_vrs_ranks.csv](esports/cs2_vrs_ranks.csv) | 20,831 |
| [dota2_pro_matches.csv](esports/dota2_pro_matches.csv) | 76,936 |
| [dota2_teams.csv](esports/dota2_teams.csv) | 22,340 |
| [valorant_liquipedia_series.csv](esports/valorant_liquipedia_series.csv) | 3,891 |
| [valorant_maps.csv](esports/valorant_maps.csv) | 8,944 |

Pushbuild is not affiliated with the data's original publishers. Corrections: hello@pushbuild.com
