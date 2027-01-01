# Road Numbering Atlas

Simple, interactive maps for exploring road-numbering patterns across **Spain**, **France**, **Japan**, **Brazil**, **Finland**, **Portugal**, and **Thailand** — built for fun and GeoGuessr study.

Fully vibe coded :)

## What's Inside
- **Spain** — Mainland Spain, Balearic Islands, Canary Islands, Ceuta & Melilla (52 territories) across Expressway, National, Regional, and Provincial roads, plus **17** curated patterns.
- **France** — All 13 regions and 96 metropolitan departments with Autoroutes (`A`), Nationales (`N`), and Départementales (`D`), plus **5** curated patterns.
- **Japan** — All 8 regions and 47 prefectures with Expressways (`E`), National Routes (`N`), and Prefectural roads (`P`), bilingual Romaji/Japanese city labels, plus **12** curated patterns (including ordered `N101–244` and countrywide `Hokkaido P1xxx`).
- **Brazil** — All 27 federative units with National (`BR`) and State roads, plus **16** curated patterns (National `BR-0xx–3xx`, multi-state Federal System, `3xx` diagonal parity ramps, São Paulo Even/Odd distance & azimuth toggle, merged `PB/PE`, `GO-2xx`, `SE-2xx`, `LMG-6xx–8xx`, and countrywide `AMG` 4-digit). Coincident federal prefixes (`MGC`, `CMG`, `RSC`, `PRC`, `PRT`) are mapped cleanly to `BR`.
- **Finland** — All 19 regions (*maakunta*, including Åland) with National (`Vt`), Main (`Kt`), Regional (`St`), Connecting (`Yt`), and mainland `E`-Roads, bilingual city labels, color-coded road-type swatches, plus **13** curated patterns (including `Vt 1–7`, `Kt 40–98`, the 9-zone `3d+4d` system, and Åland `Lv`).
- **Portugal** — All 18 mainland districts with Motorways (`A`), Complementary Routes (`IC`), National (`N`, normalized from `EN`), Regional (`R`, normalized from `ER`), and `E`-Roads (islands, municipal `EM`/`CM`, and `A`-overlapped `IP` excluded), plus **5** curated patterns (`N/R 1xx/2xx/3xx` North→South ladders, `N 12–18`, and `IC 15–22` Lisbon Metro).
- **Thailand** — All 77 provinces and 6 regions with Motorways (`M`), 1–4 digit National Highways, and DORR (`ทช.`) Provincial roads (`5,158` unique routes across `77/77` provinces), bilingual English/Thai labels, plus **5** curated patterns (National `1–4`, `11–44`, `1xx–4xx / xxxx`, `Capital Rings & Bypasses`, and the non-geographic **`Parent Highway Link`** rule with `1xxx→1d`–`4xxx→4d` class toggles, `Linked / Unmatched / None` filter, and province stepper).
- **`Patterns` tab** — Sortable by road type/number or study rating (1★–5★), with a collapsible scoring methodology based on scope, spatial purity, scan difficulty, learnability, road-km encounter share, Shannon-entropy zone resolution, and coverage.
- Unified **`Color by: 1st digit · 2nd digit`** toggle (defaults to 1st digit, auto-switches to 2nd digit when narrowed to a single first digit; format palette for `RM-A–F`).
- Multi-token search (e.g., `A13 la rioja`, `D512 63`, `P12 hokkaido`, `東京`, `BR-453`, `LMG 700`, `AMG 1000`, `Vt 4`, `EN125`, `23x`), prefix tag highlighting, and optional border/city layers.
- Self-contained static HTML files — no external CDNs or map tile servers required.

## Data Attribution
Road and administrative border data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).

## Note
This project was vibe coded, so expect the occasional quirk! Issues and suggestions are welcome.
