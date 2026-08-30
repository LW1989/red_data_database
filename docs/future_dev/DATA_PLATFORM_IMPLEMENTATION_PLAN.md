# Implementation Plan: Spatial Data Platform (`raw_` → `staging_` → `core_` → `marts_`)

**Status:** proposal for implementation — nothing in this document is built yet
**Author:** derived from the "company-wide data platform with a spatial backbone" concept note and the `data_used.xlsx` raw-data inventory (sheet `01_Rohdaten`)
**Scope:** turns `red_data_database` from a Zensus-loading repository into the platform described in the concept note
**Decision owner:** Lutz
**Branch:** `refactor/data-platform-architecture`

---

## 0. Summary and the decisions this plan makes

The concept note recommends **Postgres + PostGIS + dbt, with a conformed spatial backbone built first**. This repository already runs PostGIS (on `postgis/postgis:15-3.4`), is grid-centric, and carries a (currently non-functional) dbt project. So this is not a greenfield build — it is a **re-layering of an existing, populated database**, plus **two entirely new source domains** that the Excel adds: **ALKIS Hausumringe Niedersachsen** and **GTFS ÖPNV Niedersachsen/Bremen**, and one that the Excel names but the repo does not contain at all: **Wahlbezirksgeometrien**.

Decisions this plan takes (open points still needing Lutz's sign-off are listed at the end of §16):

| # | Decision | Choice |
|---|---|---|
| D1 | Where the platform lives | **This repo, renamed in purpose.** It already holds the largest asset (38 M grid cells, ~120 fact tables). Moving it is more expensive than growing it. The collector stays a separate source. |
| D2 | Storage engine | **Postgres 16 + PostGIS 3.4+, single instance.** The repo pins Postgres 15 today; the major-version upgrade is a Phase 0 task, not an ongoing dependency. No lakehouse — revisit criteria in §15. |
| D3 | Transformation tool | **dbt-core with the Postgres adapter**, promoted from `tests/dbt/` to a first-class `dbt/` project. |
| D4 | Layering | **Four schema families**: `raw_*`, `stg_*`, `core_*`, `marts_*`. The existing `zensus`, `analytics`, `housing` schemas become legacy and are retired behind compatibility views (§12). |
| D5 | Canonical join grain | **The 100 m INSPIRE grid cell** is the universal spatial join key. Everything else (address, building, stop, offer, Wahlbezirk) carries a `grid_id_100m`. |
| D6 | Geocoding | **Self-hosted Photon as primary, ALKIS building match as the authoritative override where NDS coverage exists, Nominatim as fallback.** Public Nominatim stops being on the critical path. |
| D7 | Political working level | **Wahlbezirk** is the headline mart grain, per the Excel: *"Alle anderen Daten auf die politische Arbeitsebene Wahlbezirk zusammenfassen."* |
| D8 | Rent offers | **SCD2 change-data-capture, monthly partitions**, versioned only on price/size/rooms/address changes. |
| D9 | GTFS retention | **Raw `stop_times` kept for the current + 2 feed versions only**; the long-lived asset is the derived per-stop service profile. |

**What must be built first, in order:** canonical address + geocoder → grid/admin/Wahlbezirk backbone + crosswalks → one vertical slice (rent offers → address → grid → Wahlbezirk profile). Everything after that is repetition.

---

## 1. Inputs to this plan

### 1.1 The concept note

Postgres + PostGIS + dbt; four schema families; geocode once centrally; stable spatial join keys instead of ad-hoc point-in-polygon; bitemporality only where boundaries actually move; marts are wide and denormalised with an explicit grain statement; access over NetBird with three roles; build order 1–6.

### 1.2 The Excel (`data_used.xlsx`, sheet `01_Rohdaten`)

Four raw sources. The sheet's own framing matters: *"Rohdaten … werden nicht 1:1 als Karte gezeigt, sondern bilden die Grundlage für verständliche Core-Layer und Analysen."* That is exactly the `raw_` → `core_` split below.

| Source | Contents | Spatial level | Time | Caveat named in the Excel |
|---|---|---|---|---|
| **Wahlbezirksgeometrien** | Wahlbezirksnummer/-name, Gemeinde, Geometrie, Datenstand, Quelle | Wahlbezirk / Stimmbezirk | per election, per municipal division | boundaries change between elections; **Datenstand must be carried** |
| **Zensus 2022** | population, age, citizenship/country of birth, households, families, rent, ownership, vacancy, floor area, building age, heating, energy source | **primarily 100 × 100 m**, plus 1 km / 10 km | Stichtag 15.05.2022 | statistical disclosure control: small cells altered or suppressed |
| **ALKIS Hausumringe Niedersachsen** | building geometry, AGS, object ID, official building function (**GFK**) — Wohngebäude, Schule, Kita, Krankenhaus, Gewerbe, Feuerwehr … | individual building | continuously maintained cadastre | GFK is the *predominant* function; **one site can be several buildings**; actual use not fully captured |
| **GTFS ÖPNV Niedersachsen/Bremen** | stops, stations, routes, modes, trips, arrival/departure times, service days, shapes | stop, route, single trip | current timetable, needs refresh | **planned** timetable only; delays/cancellations need realtime data |

The Excel's "Wofür besonders nützlich?" column is the requirements spec for the marts:
- Wahlbezirk = the aggregation target for everything else.
- Zensus = social structure, rent/housing situation, age, families, heating and building stock.
- ALKIS = building structure, **social infrastructure**, commerce/industry, residential buildings, spatial density.
- GTFS = **not just where the stops are, but actual service quality**: frequency (Takt), evening/weekend service, route variety, reachability.

---

## 2. Where this repository actually stands today

An honest audit, because the migration plan depends on it.

### 2.1 What exists and works

| Asset | Detail |
|---|---|
| `zensus.ref_grid_{100m,1km,10km}` | 38,287,676 / 133,398 / 1,339 rows (per `DATABASE_TABLES_DOCUMENTATION.md`, 2026-01-05), `GEOMETRY(POLYGON, 3035)`, GIST-indexed, validity + SRID check constraints |
| `zensus.fact_zensus_{1km,10km}_*` | 41 auto-generated wide tables each, from `scripts/generate_schema.py` |
| `zensus.fact_zensus_100m_*` | ~17 documented tables, 2.3–2.8 M rows each |
| `zensus.ref_federal_state / ref_county / ref_municipality` | VG250, ARS as PK, `beginn` date |
| `zensus.ref_electoral_district` + `fact_election_structural_data` | Bundestags-**Wahlkreise** 2017/2021/2025, 52-column structural table |
| `zensus.ref_lwu_properties` | 5,468 Berlin LWU parcels |
| `analytics.fact_lwu_weighted_stats` + `view_lwu_stats_geo` | the areal/dasymetric weighting result — **the prototype of the crosswalk logic this plan generalises** |
| `housing.properties` | ~15 k geocoded rental listings, daily sync from `housing_scraper_db`, 99.4 % geocoding success |
| `housing.geocoding_cache` | DB-backed cache, ~90 % API-call reduction |
| ETL | German decimal/em-dash normalisation, reprojection, chunked loads, grid-id validation |

### 2.2 Structural gaps against the target architecture

1. **No layering.** ETL writes directly into the tables analysts query. `zensus.fact_*` is simultaneously the landing zone and the consumption surface. There is no place to change a definition without breaking a notebook.
2. **The dbt project is decorative.** `tests/dbt/` has `dbt_project.yml`, `packages.yml` and a `models/schema.yml`, but **zero `.sql` models** and no `profiles.yml`. Worse, `schema.yml` tests models that do not exist under those names:
   - `fact_zensus_1km_demography` → actual table is `fact_zensus_1km_bevoelkerungszahl`
   - `fact_zensus_1km_age_5klassen` → actual is `fact_zensus_1km_alter_in_5_altersklassen`
   - `fact_zensus_1km_miete` with columns `durchschn_miete_qm` / `anzahl_wohnungen` → actual is `fact_zensus_1km_durchschnittliche_nettokaltmiete_und_anzahl_der_wohnungen`
   `dbt build` cannot currently run. Any statement that "we have dbt tests" is not true today.
3. **Two geometry SRIDs.** Everything is EPSG:3035 except `housing.properties.geom`, which is `GEOMETRY(POINT, 4326)`. Every join between listings and grids currently needs an on-the-fly `ST_Transform`, which cannot use the GIST index on the transformed side.
4. **`grid_id` is a non-standard, centre-point variant.** `etl/load_grids.py:78-82` and `etl/load_zensus.py:193-197` both build `CRS3035RES{size}mN{y_mp}E{x_mp}` from the **cell-centre** coordinates. The official Destatis/INSPIRE `GITTER_ID_*` uses the **SW corner** — half a cell offset. Internally consistent, so today's joins work; but any new source carrying official INSPIRE ids (future Zensus deliveries, third-party grid products) will silently fail to join. **Verify on a sample and decide (§16, O4).**
5. **Silent id-convention mixing.** `etl/load_zensus.py:200-202`: if `x_mp_*`/`y_mp_*` are missing, it falls back to the CSV's own `GITTER_ID` and only logs a warning. That writes corner-coordinate ids into a column otherwise holding centre-coordinate ids. This must become a hard failure.
6. **No CDC anywhere.** `housing.properties` is upserted on `internal_id`; a price change overwrites the old price. `first_seen`/`last_seen` exist, but the price history is gone. This is precisely the modelling decision the concept note calls "worth more than any engine choice", and it is currently the wrong way round.
7. **No partitioning** on any table, including the one table that will grow.
8. **Geocoding depends on the public Nominatim endpoint.** `etl/geocoding.py:203` hits `https://nominatim.openstreetmap.org/search` at 1 req/s. That is fine for 15 k listings and impossible for 200–400 k housing-company addresses plus millions of ALKIS buildings, and it is against the OSM usage policy at that volume. `scripts/test_photon_geocoding.py` shows the bake-off has already started.
9. **Roles are too coarse.** `scripts/create_roles.sql` grants `zensus_app` INSERT/UPDATE/DELETE on *all* of `zensus`, and `zensus_readonly` SELECT on *all* of `zensus` — including the landing tables. No `CONNECTION LIMIT`, no `statement_timeout`, passwords in the file.
10. **The database port is published on all interfaces.** `docker-compose.yml` maps `"${POSTGRES_PORT:-5432}:5432"`, which binds `0.0.0.0`. The concept note's §7.1 requires the opposite.
11. **No schema-migration tooling.** `migrations/` holds one hand-written `.sql`; `docker/init/*.sql` only runs on an empty volume. There is no way to apply a change to the live database reproducibly.
12. **Hardcoded election years.** `chk_election_year CHECK (election_year IN (2017, 2021, 2025))` needs a DDL change per election, and cannot express Landtags- or Kommunalwahlen at all — which is exactly what Wahlbezirke require.

### 2.3 Defects worth fixing while passing through

| Where | Problem |
|---|---|
| `docker/init/06_lwu_weighted_stats_schema.sql` | table is created as `analytics.fact_lwu_weighted_stats`, but every `COMMENT ON COLUMN` targets `zensus.fact_lwu_weighted_stats` — those statements error out on a fresh init |
| `etl/geocoding.py` `GeocodingCache.get()` | reads the result row by positional index (`row[7]` for `success`); any column added to `housing.geocoding_cache` silently corrupts the cache read |
| `housing.geocoding_cache` | the created schema (`address_hash` PK, `address`, `hit_count`) does not match `DATABASE_TABLES_DOCUMENTATION.md` (`id SERIAL`, `original_address`, `used_count`) — documentation drift |
| `.gitignore` | ignores `Implementation_notes/` while those files are tracked |
| `README.md` | 55 kB, mixing user setup, server deployment and operations; the reason nobody reads it |

---

## 3. Gap analysis: Excel sources vs. repository

| Excel source | In repo? | Work required |
|---|---|---|
| Zensus 2022 (100 m / 1 km / 10 km) | ✅ loaded | re-layer into `raw_zensus` → `stg_zensus` → `core_zensus`; add a metric catalogue and disclosure-control flags |
| Wahlbezirksgeometrien | ❌ **absent** — the repo has Bundestags-*Wahlkreise* (299 districts), which are a different, much coarser object | build `raw_collector` ingest + bitemporal `core_spatial.wahlbezirk` + crosswalks. **This is the headline gap.** |
| ALKIS Hausumringe Niedersachsen | ❌ absent | new STAC-based loader, GFK catalogue seed, `core_building.building` + site clustering |
| GTFS ÖPNV NDS/HB | ❌ absent | new GTFS loader (9 files), feed versioning, `core_transit` service-profile model, accessibility crosswalk |

Two sources named in the concept note but *not* in the Excel — housing-company addresses and rent offers — already exist in the repo as `housing.properties`. They stay in scope; the Excel's four are additive.

---

## 4. Target architecture

```
 SOURCES                       INGEST                SYSTEM OF RECORD + WAREHOUSE            CONSUME
┌──────────────────────┐   ┌───────────────┐   ┌──────────────────────────────────────┐  ┌─────────────┐
│ Red Data Collector   │   │ Python        │   │  Postgres 16 + PostGIS               │  │ Python / R  │
│ Destatis Zensus 2022 │   │ loaders       │   │                                      │  │ GeoPandas   │
│ LGLN ALKIS (STAC)    │──▶│ etl/loaders/  │──▶│  raw_*   ← loaders only              │─▶│ QGIS        │
│ GTFS NDS/HB          │   │  + geocoder   │   │  stg_*   ┐                           │  │ notebooks   │
│ BKG VG250            │   │  (Photon,     │   │  core_*  ├ dbt build                 │  │ DBeaver     │
│ Bundeswahlleiter     │   │   self-hosted)│   │  marts_* ┘                           │  └─────────────┘
│ housing_scraper_db   │   │               │   │                                      │   over NetBird
└──────────────────────┘   └───────────────┘   └──────────────────────────────────────┘   (§10.2)
                                    ▲                          ▲
                                    └────── scheduler ─────────┘
                                     (systemd timers / APScheduler:
                                      loaders, then `dbt build`)
```

### 4.1 Schema families

Four families. Multiple schemas per family are fine; a **fifth family is not**.

```
raw_collector      raw_zensus       raw_vg250      raw_btw
raw_alkis          raw_gtfs         raw_immo
        ↓ 1:1, append-only, loaded by Python, never hand-edited

stg_collector      stg_zensus       stg_vg250      stg_btw
stg_alkis          stg_gtfs         stg_immo
        ↓ dbt views: cast, rename, dedupe, no joins, no business logic

core_spatial       ← the backbone: address, grids, admin units, Wahlbezirke, crosswalks
core_zensus        ← conformed census metrics + disclosure-control flags
core_building      ← ALKIS buildings and sites
core_transit       ← GTFS stops and service profiles
core_housing       ← rent offers (SCD2) and company portfolios
core_election      ← results and structural data, Wahlkreis and Wahlbezirk
        ↓ dbt tables/incremental: conformed, source-independent entities

marts_wahlbezirk   ← the political working level (headline mart)
marts_housing      marts_socioeconomic   marts_infrastructure   marts_elections
        ↓ dbt tables: wide, denormalised, one documented grain per table
```

**Dependency rule, enforced in code review and by a dbt check:** `stg_*` may only read `raw_*` of the same source. `core_*` may read `stg_*` and `core_spatial`. Nothing outside `core_spatial` may define its own geography. `marts_*` may read `core_*` only. No model ever reads `raw_*` except its own staging model.

### 4.2 Naming conventions

| Object | Convention | Example |
|---|---|---|
| raw table | source's own name, lowercased | `raw_gtfs.stop_times` |
| staging model | `stg_<source>__<entity>` | `stg_alkis__hausumringe` |
| core entity | singular noun | `core_spatial.address` |
| crosswalk | `xw_<from>_<to>` | `core_spatial.xw_grid100m_wahlbezirk` |
| mart | plural / grain-descriptive | `marts_wahlbezirk.wahlbezirk_profile` |
| geometry column | `geom` (EPSG:3035), `geom_4326` where a web/export copy is needed | |
| grid key | `grid_id_100m`, `grid_id_1km`, `grid_id_10km` | |
| bitemporal | `valid_from` / `valid_to` (business), `loaded_at` / `superseded_at` (system) | |

---

## 5. The spatial backbone: `core_spatial`

This is the part that is expensive to retrofit, so it is built first. Everything below is proposed DDL — column lists are meant to be reviewed and adjusted, the *structure* is the proposal.

### 5.1 Canonical address

One address identity for the whole company. Every source resolves to it; nobody geocodes independently again.

```sql
CREATE SCHEMA IF NOT EXISTS core_spatial;

CREATE TABLE core_spatial.address (
    address_key       TEXT PRIMARY KEY,          -- deterministic hash, see below
    -- normalised components
    street            TEXT NOT NULL,             -- expanded: "Str." -> "Straße"
    house_number      INTEGER,                   -- 12  from "12a", "12-14"
    house_number_sfx  TEXT,                      -- 'a' from "12a"
    house_number_to   INTEGER,                   -- 14  from "12-14", else NULL
    postcode          TEXT,
    city              TEXT,
    ags               TEXT REFERENCES core_spatial.admin_unit(ags_or_key),  -- see 5.3
    -- geometry
    geom              GEOMETRY(POINT, 3035) NOT NULL,
    geom_4326         GEOMETRY(POINT, 4326)
                      GENERATED ALWAYS AS (ST_Transform(geom, 4326)) STORED,
    -- provenance and quality
    geocoder          TEXT NOT NULL,             -- 'alkis' | 'photon' | 'nominatim' | 'plz_centroid'
    match_type        TEXT NOT NULL,             -- 'building' | 'house_number' | 'street' | 'postcode' | 'city'
    confidence        NUMERIC NOT NULL,          -- 0..1, comparable across geocoders (see 5.2)
    geocoded_at       TIMESTAMPTZ NOT NULL,
    alkis_building_id TEXT,                      -- set where an authoritative match exists
    -- denormalised join keys (the whole point of the backbone)
    grid_id_100m      TEXT NOT NULL,
    grid_id_1km       TEXT NOT NULL,
    grid_id_10km      TEXT NOT NULL,
    -- lineage
    first_source      TEXT NOT NULL,             -- 'immo' | 'collector' | 'lwu' | ...
    source_count      INTEGER NOT NULL DEFAULT 1,
    loaded_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_address_srid CHECK (ST_SRID(geom) = 3035),
    CONSTRAINT chk_address_confidence CHECK (confidence BETWEEN 0 AND 1)
);

CREATE INDEX idx_address_geom      ON core_spatial.address USING GIST (geom);
CREATE INDEX idx_address_grid100m  ON core_spatial.address (grid_id_100m);
CREATE INDEX idx_address_ags       ON core_spatial.address (ags);
CREATE INDEX idx_address_street    ON core_spatial.address (postcode, street, house_number);
```

**`address_key` is deterministic**, not a sequence — so two sources that describe the same address land on the same row without a lookup:

```sql
CREATE FUNCTION core_spatial.make_address_key(
    street TEXT, hnr INTEGER, sfx TEXT, hnr_to INTEGER, plz TEXT, city TEXT
) RETURNS TEXT LANGUAGE sql IMMUTABLE AS $$
    SELECT md5(
        lower(unaccent(coalesce(street, '')))   || '|' ||
        coalesce(hnr::text, '')                 || '|' ||
        lower(coalesce(sfx, ''))                || '|' ||
        coalesce(hnr_to::text, '')              || '|' ||
        coalesce(plz, '')                       || '|' ||
        lower(unaccent(coalesce(city, '')))
    );
$$;
```

Requires the `unaccent` extension (add to `docker/init/01_extensions.sql` alongside `postgis`; also add `pg_trgm` for fuzzy street matching and `btree_gist`).

**German house-number parsing** is where the geocoders diverge (concept note §10), so it is done *once*, in one place, before geocoding:

| Input | `house_number` | `house_number_sfx` | `house_number_to` |
|---|---|---|---|
| `12` | 12 | NULL | NULL |
| `12a`, `12 A`, `12/a` | 12 | `a` | NULL |
| `12-14`, `12 - 14` | 12 | NULL | 14 |
| `12a-12c` | 12 | `a` | 12 (sfx range → keep `a`, flag) |
| `12 1/2` | 12 | `1/2` | NULL |

The existing `_expand_abbreviations()` and `_normalize_german_chars()` in `etl/geocoding.py:211-273` are the right starting point and should be lifted into a shared `etl/normalize/address.py`, unit-tested against a fixture file of real housing-company addresses.

### 5.2 Geocoding, once and centrally

**Cascade, highest authority first. A lower tier never overwrites a higher-tier match.**

| Tier | Source | `match_type` | `confidence` | Notes |
|---|---|---|---|---|
| 1 | ALKIS building with matching address attributes (NDS only) | `building` | 1.00 | authoritative cadastre; only available where ALKIS is loaded |
| 2 | Self-hosted **Photon** house-number hit | `house_number` | 0.90 | primary geocoder |
| 3 | Photon street hit + interpolation | `street` | 0.60 | flag: do not use for 100 m grid assignment without review |
| 4 | Nominatim fallback | as returned | 0.85 / 0.55 | rate-limited, only for Photon misses |
| 5 | Postcode centroid | `postcode` | 0.20 | never used in a mart without an explicit filter |

**Photon over Nominatim** as the default (D6), because: it is built for typed/partial German addresses, it is trivially self-hostable from a prebuilt Germany index, it has no rate limit once self-hosted, and it returns a comparable score. Nominatim self-hosting needs a full OSM import and a much heavier box. The bake-off must still be run (`scripts/test_photon_geocoding.py` vs `scripts/test_nominatim_geocoding.py`) on **a stratified sample of ≥ 500 real housing-company addresses**, scored on: house-number hit rate, `12a`/`12-14` handling, wrong-Gemeinde rate (checked against `core_spatial.admin_unit` via point-in-polygon), and median distance to the ALKIS building where one exists. Record the result in `docs/future_dev/GEOCODER_BAKEOFF.md`.

Deployment: add a `photon` service to `docker-compose.yml`, bound to the internal network only, with the Germany extract mounted read-only. Budget ~10 GB disk and ~4 GB RAM for the Germany index.

**Cache**: keep `housing.geocoding_cache`, but move it to `core_spatial.geocode_cache`, key it on the *normalised* address key (not an MD5 of a free-text string), add `geocoder` to the key so a Photon and a Nominatim result can coexist, and fix the positional row access noted in §2.3.

### 5.3 Administrative units, bitemporal

Replaces the three separate `ref_federal_state` / `ref_county` / `ref_municipality` tables with one hierarchy table — because crosswalks, election joins and ALKIS AGS lookups all want "give me the unit at level X valid on date D" without a three-way UNION.

```sql
CREATE TABLE core_spatial.admin_unit (
    admin_key    TEXT PRIMARY KEY,          -- ars || '@' || valid_from
    ars          TEXT NOT NULL,             -- 2 / 5 / 12 digits by level
    ags          TEXT,                      -- 8-digit, NULL above Gemeinde level
    level        TEXT NOT NULL,             -- 'bund' | 'land' | 'kreis' | 'gemeinde'
    name         TEXT NOT NULL,
    bez          TEXT,
    nuts         TEXT,
    parent_ars   TEXT,
    valid_from   DATE NOT NULL,             -- VG250 "beginn"
    valid_to     DATE NOT NULL DEFAULT 'infinity',
    geom         GEOMETRY(MULTIPOLYGON, 3035) NOT NULL,
    loaded_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_admin_srid CHECK (ST_SRID(geom) = 3035),
    CONSTRAINT chk_admin_level CHECK (level IN ('bund','land','kreis','gemeinde')),
    EXCLUDE USING gist (ars WITH =, daterange(valid_from, valid_to) WITH &&)
);
```

The `EXCLUDE` constraint (needs `btree_gist`) makes overlapping validity ranges for the same ARS **impossible**, which is the only reliable way to keep a bitemporal table honest. Current VG250 geometries are `GEOMETRY(GEOMETRY, 3035)` to accommodate islands; normalise to `MULTIPOLYGON` on load with `ST_Multi()`.

### 5.4 Grids

`ref_grid_100m` (38.3 M rows) moves to `core_spatial.grid_100m` unchanged in content. Two additions:

```sql
ALTER TABLE core_spatial.grid_100m
    ADD COLUMN grid_id_inspire TEXT,           -- official SW-corner id, see §2.2 (4)
    ADD COLUMN x_mp INTEGER NOT NULL,
    ADD COLUMN y_mp INTEGER NOT NULL,
    ADD COLUMN centroid GEOMETRY(POINT, 3035)
        GENERATED ALWAYS AS (ST_SetSRID(ST_MakePoint(x_mp, y_mp), 3035)) STORED;
```

**Never point-in-polygon against 38 M rows to find a cell.** The grid is regular, so the cell id is arithmetic:

```sql
CREATE FUNCTION core_spatial.grid_id_100m(g GEOMETRY)
RETURNS TEXT LANGUAGE sql IMMUTABLE PARALLEL SAFE AS $$
    SELECT 'CRS3035RES100mN' || (floor(ST_Y(p) / 100) * 100 + 50)::bigint
                 ||       'E' || (floor(ST_X(p) / 100) * 100 + 50)::bigint
    FROM (SELECT ST_Transform(g, 3035) AS p) s;
$$;
```

(`+ 50` because this repo's ids are centre-point based — see §2.2 (4). If O4 resolves to the official INSPIRE convention, drop the `+ 50` and regenerate. **Validate the function against 10 000 sampled rows of `core_spatial.grid_100m` before trusting it** — a single dbt test `assert grid_id_100m(centroid) = grid_id` over the whole table is the acceptance criterion.)

This turns "which cell is this address in?" from a spatial index lookup into arithmetic, which matters when it runs against millions of ALKIS buildings.

### 5.5 Wahlbezirke — the new object

Not in the repo today. Bitemporal by necessity: the Excel explicitly warns *"Wahlbezirke können sich zwischen Wahlen ändern; Datenstand muss mitgeführt werden."*

```sql
CREATE TABLE core_spatial.wahlbezirk (
    wahlbezirk_key   TEXT PRIMARY KEY,      -- ags || '-' || wahlbezirk_nr || '@' || gebietsstand
    ags              TEXT NOT NULL,
    wahlbezirk_nr    TEXT NOT NULL,         -- TEXT: municipalities use '001', '12A', '0102'
    name             TEXT,
    bezirk_type      TEXT NOT NULL,         -- 'urnenwahlbezirk' | 'briefwahlbezirk' | 'stimmbezirk'
    gebietsstand     DATE NOT NULL,         -- the Excel's "Datenstand"
    valid_from       DATE NOT NULL,
    valid_to         DATE NOT NULL DEFAULT 'infinity',
    geom             GEOMETRY(MULTIPOLYGON, 3035) NOT NULL,
    area_m2          NUMERIC GENERATED ALWAYS AS (ST_Area(geom)) STORED,
    source           TEXT NOT NULL,         -- 'collector' | 'kommune_direct' | ...
    source_url       TEXT,
    quality_flag     TEXT,                  -- 'official' | 'reconstructed' | 'approximate'
    loaded_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_wb_srid  CHECK (ST_SRID(geom) = 3035),
    CONSTRAINT chk_wb_valid CHECK (ST_IsValid(geom)),
    EXCLUDE USING gist (ags WITH =, wahlbezirk_nr WITH =,
                        daterange(valid_from, valid_to) WITH &&)
);
CREATE INDEX idx_wahlbezirk_geom ON core_spatial.wahlbezirk USING GIST (geom);
CREATE INDEX idx_wahlbezirk_ags  ON core_spatial.wahlbezirk (ags, gebietsstand);
```

Three things this must handle that Wahlkreise do not:
- **Briefwahlbezirke have no geometry.** They are administrative containers for postal votes. Model them as rows with `geom` NULL — which means `geom` cannot be `NOT NULL`; either relax it or hold them in a sibling table `core_spatial.wahlbezirk_nongeo`. Recommendation: **sibling table**, so every geometry query stays simple, plus a union view for result joins.
- **Coverage is partial and will stay partial.** Not every Kommune publishes geometries. `quality_flag` and an explicit coverage mart (`marts_wahlbezirk.coverage_by_gemeinde`) keep that visible instead of silently producing gaps.
- **Renumbering between elections.** `wahlbezirk_nr` is stable only within a `gebietsstand`. Any time series across elections must go through an explicit `core_spatial.xw_wahlbezirk_wahlbezirk` mapping (area-weighted, built once per new Gebietsstand), never through the number.

### 5.6 Crosswalks — the reusable apportionment layer

This generalises `analysis/lwu_statistics/calculate_lwu_weighted_stats.py`, which already does exactly the right thing (`ST_Intersection` / `ST_Area` overlap ratios, then weighting by `anzahlwohnungen` or `insgesamt_gebaeude`) but in Python, for one property set, un-tested and non-reusable.

```sql
CREATE TABLE core_spatial.xw_grid100m_wahlbezirk (
    grid_id_100m     TEXT NOT NULL,
    wahlbezirk_key   TEXT NOT NULL,
    overlap_area_m2  NUMERIC NOT NULL,
    area_ratio       NUMERIC NOT NULL,   -- overlap / grid cell area   (10 000 m²)
    pop_weight       NUMERIC,            -- dasymetric: area_ratio × cell population
    PRIMARY KEY (grid_id_100m, wahlbezirk_key)
);
```

Same shape for `xw_grid100m_admin`, `xw_grid100m_wahlkreis`, `xw_address_grid100m` (trivial, 1:1), `xw_building_grid100m`, `xw_stop_grid100m`.

**Two weighting schemes, and the choice is not cosmetic:**

- `area_ratio` — correct for *extensive* physical quantities (land area, building footprint area).
- `pop_weight` = `area_ratio × Einwohner(cell)` — correct for *socio-demographic* aggregation, because population is not uniformly distributed inside a cell that is half forest. Use `core_zensus.grid_100m_population` as the weight surface.

A dbt macro makes the choice explicit at the call site and prevents everyone from rewriting it:

```sql
-- dbt/macros/spatial/apportion.sql
{% macro apportion(fact_relation, value_col, weight_col, xw_relation, target_key) %}
select
    xw.{{ target_key }},
    sum(f.{{ value_col }} * xw.{{ weight_col }}) as {{ value_col }}_apportioned,
    sum(xw.{{ weight_col }})                     as weight_total
from {{ fact_relation }} f
join {{ xw_relation }} xw using (grid_id_100m)
group by 1
{% endmacro %}
```

and for ratio metrics (rent per m², heating shares), the weighted-mean form the LWU script already implements:

```sql
{% macro weighted_mean(value_col, weight_col) %}
    sum({{ value_col }} * {{ weight_col }}) / nullif(sum({{ weight_col }}), 0)
{% endmacro %}
```

**Build cost.** `xw_grid100m_wahlbezirk` over full NDS is the one expensive spatial operation in the platform. Mitigations: build it incrementally per `gebietsstand` (only new/changed Wahlbezirke), restrict the grid side with `&&` on the bounding box before `ST_Intersection`, and use `ST_Subdivide` on Wahlbezirk polygons with very high vertex counts. Expect minutes, not hours, once bbox-restricted.

---

## 6. Source-by-source ingestion design

### 6.1 Zensus 2022 (existing, re-layered)

**Keep the wide tables.** Unpivoting 40 datasets × 3 M cells into a long `(grid_id, metric, value)` table would produce 300 M+ rows to solve a discoverability problem that a catalogue solves for free.

- `raw_zensus.*` — the current `zensus.fact_zensus_*` tables, moved as-is (`ALTER TABLE ... SET SCHEMA`, so no data copy).
- `stg_zensus__<dataset>` — views: rename columns to house convention, drop the redundant `x_mp`/`y_mp` (they are derivable from `grid_id`), cast.
- `core_zensus.grid_100m_<theme>` — tables for the themes actually used, each carrying disclosure-control quality columns:

```sql
    kategorie_summe   NUMERIC,  -- sum of the category columns
    sum_ratio         NUMERIC,  -- kategorie_summe / insgesamt_*  (typically 0.90–0.95)
    is_disclosure_affected BOOLEAN GENERATED ALWAYS AS (sum_ratio < 0.98) STORED
```

This makes the known Zensus issue (documented in `DATABASE_TABLES_DOCUMENTATION.md`: categories sum to 90–95 % of the total for **100 % of rows** in the heating/energy/Baujahr tables) a first-class, queryable fact rather than a paragraph in a README. Every mart built on these carries the flag forward.

- `core_zensus.metric_catalog` — a **dbt seed**, one row per (dataset, column): German label, English label, unit, grid sizes available, whether disclosure-affected, source URL. This is simultaneously the data dictionary from concept note §7 and the input to `dbt docs`.

`scripts/generate_schema.py` stays, retargeted at `raw_zensus`, and additionally emits the seed rows for the catalogue instead of only DDL.

### 6.2 Wahlbezirksgeometrien (new)

Source: Red Data Collector / municipalities. Formats will be heterogeneous (GeoJSON, Shapefile, WFS, occasionally PDF-derived).

```
etl/loaders/load_wahlbezirke.py
    --source collector --ags 03241 --gebietsstand 2026-09-13 --file <path|url>
```

Loader contract:
1. Read with GeoPandas, reproject to 3035, `ST_Multi`, `buffer(0)` invalid geometries (already the repo's pattern in `load_grids.py:95`).
2. Write to `raw_collector.wahlbezirk_import` **append-only**, with `import_id`, `ingested_at`, source file hash, and every original attribute retained in a `attrs JSONB` column. Never mutate a prior import.
3. dbt `stg_collector__wahlbezirke` picks the latest import per `(ags, gebietsstand)`.
4. `core_spatial.wahlbezirk` is built as a **dbt snapshot** (`dbt snapshot`, `strategy='check'` on a geometry hash) so boundary changes produce new validity rows automatically rather than silent overwrites.

Validation gates (dbt tests, severity `error`):
- geometries valid, SRID 3035, non-empty
- within the municipality: `ST_Within(wb.geom, ST_Buffer(gemeinde.geom, 50))` — 50 m tolerance for digitisation differences
- **the Wahlbezirke of one Gemeinde tile that Gemeinde**: `sum(area) BETWEEN 0.95 AND 1.02 × gemeinde_area` (warn), and pairwise overlap area < 1 % of the smaller polygon (error)
- `wahlbezirk_nr` unique within `(ags, gebietsstand)`

### 6.3 ALKIS Hausumringe Niedersachsen (new)

Source: `https://alkis.stac.lgln.niedersachsen.de/collections/alkis-hausumringe` — a **STAC** collection, so the loader paginates items and fetches assets rather than downloading one file.

```
etl/loaders/load_alkis.py
    --collection alkis-hausumringe
    --bbox <minx,miny,maxx,maxy> | --ags <list>
    --since <datetime>          # STAC datetime filter for incremental refresh
```

```sql
CREATE TABLE raw_alkis.hausumringe (
    oid            TEXT NOT NULL,          -- ALKIS object id
    ags            TEXT,
    gfk            TEXT,                   -- Gebäudefunktion code
    attrs          JSONB,                  -- everything else the item carries
    geom           GEOMETRY(MULTIPOLYGON, 25832) NOT NULL,  -- native LGLN CRS
    stac_item_id   TEXT NOT NULL,
    stac_datetime  TIMESTAMPTZ NOT NULL,
    ingested_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (oid, stac_datetime)
);

CREATE TABLE core_building.building (
    building_id       TEXT PRIMARY KEY,       -- = oid
    ags               TEXT NOT NULL,
    gfk_code          TEXT NOT NULL,
    gfk_label         TEXT NOT NULL,          -- from the catalogue seed
    gfk_group         TEXT NOT NULL,          -- analysis grouping, see below
    geom              GEOMETRY(MULTIPOLYGON, 3035) NOT NULL,
    point_on_surface  GEOMETRY(POINT, 3035) NOT NULL,
    footprint_m2      NUMERIC NOT NULL,
    grid_id_100m      TEXT NOT NULL,
    site_id           TEXT,                   -- see site clustering below
    address_key       TEXT REFERENCES core_spatial.address(address_key),
    valid_from        DATE NOT NULL,
    valid_to          DATE NOT NULL DEFAULT 'infinity',
    CONSTRAINT chk_bld_srid CHECK (ST_SRID(geom) = 3035)
);
```

**Reprojection 25832 → 3035 happens in staging, not in the loader**, so the raw layer stays byte-faithful to the source.

**GFK catalogue.** The Gebäudefunktion codes come from the official AAA/ALKIS Objektartenkatalog. **Do not hardcode them from memory.** Load the official list into a versioned dbt seed `seeds/alkis_gfk_katalog.csv` with columns `gfk_code, gfk_label_de, gfk_group`, and add a dbt test asserting every `gfk_code` present in the data has a catalogue row (severity `error`) — so an unmapped code is a build failure, not a silently-dropped building. The `gfk_group` column is *our* analysis grouping and is the thing worth arguing about; proposed groups, matching the Excel's examples:

`wohnen` · `bildung` (Schule, Kita, Hochschule) · `gesundheit` (Krankenhaus, Praxis, Pflege) · `soziales` · `oeffentlich_sicherheit` (Feuerwehr, Polizei, Verwaltung) · `gewerbe_industrie` · `handel` · `land_forstwirtschaft` · `sonstiges` · `unbekannt`

**Site clustering** answers the Excel's caveat *"Ein Standort kann aus mehreren Gebäuden bestehen"* — counting ALKIS polygons would count a school campus as five schools:

```sql
-- core_building.site: cluster buildings of the same gfk_group within 30 m
select
    ags,
    gfk_group,
    ST_ClusterDBSCAN(geom, eps := 30, minpoints := 1) over (partition by ags, gfk_group) as cluster_seq,
    ...
from core_building.building
where gfk_group in ('bildung','gesundheit','soziales','oeffentlich_sicherheit')
```
→ `core_building.site (site_id, ags, gfk_group, building_count, total_footprint_m2, geom (convex hull), point_on_surface, grid_id_100m)`.

Sites, not buildings, are what the infrastructure mart counts. `eps = 30 m` is a starting value that must be validated against a handful of known campuses before it is trusted.

**ALKIS as a geocoding authority.** Where an ALKIS item carries address attributes, it produces a tier-1 match in `core_spatial.address` (§5.2). This is the single biggest quality win available for NDS addresses and one of the reasons ALKIS is worth loading early.

### 6.4 GTFS ÖPNV Niedersachsen/Bremen (new)

Source: `connect-niedersachsen und bremen` feed via govdata.de. A GTFS feed is a zip of CSVs; the loader is mechanical, the modelling is where the value is.

```sql
-- one row per ingested feed
CREATE TABLE raw_gtfs.feed_version (
    feed_version_id  TEXT PRIMARY KEY,      -- sha256 of the zip, first 16 chars
    feed_publisher   TEXT,
    feed_start_date  DATE,
    feed_end_date    DATE,
    downloaded_at    TIMESTAMPTZ NOT NULL,
    source_url       TEXT NOT NULL,
    file_bytes       BIGINT
);
-- raw tables mirror GTFS exactly, each with feed_version_id prepended to the PK:
--   agency, stops, routes, trips, stop_times, calendar, calendar_dates, shapes, transfers
```

`raw_gtfs.stop_times` is the volume driver (order of 5–15 M rows per state feed version). Per D9:

```sql
CREATE TABLE raw_gtfs.stop_times (...) PARTITION BY LIST (feed_version_id);
```
Keep the current + 2 previous partitions; **detach and drop older ones**. The permanent asset is the derived profile below, which is ~3 orders of magnitude smaller.

```sql
CREATE TABLE core_transit.stop (
    stop_key         TEXT PRIMARY KEY,      -- stable across feeds: hash(parent_station | name | rounded coords)
    gtfs_stop_ids    TEXT[] NOT NULL,       -- the feed-local ids that map here
    name             TEXT NOT NULL,
    geom             GEOMETRY(POINT, 3035) NOT NULL,
    grid_id_100m     TEXT NOT NULL,
    ags              TEXT,
    is_station       BOOLEAN NOT NULL,
    modes            TEXT[] NOT NULL,       -- bus, tram, rail, ferry, subway
    first_seen_feed  TEXT NOT NULL,
    last_seen_feed   TEXT NOT NULL
);

-- the durable derived asset: what service actually exists at a stop
CREATE TABLE core_transit.stop_service_profile (
    stop_key                TEXT NOT NULL,
    feed_version_id         TEXT NOT NULL,
    reference_week          DATE NOT NULL,   -- the Monday of the sampled week
    dep_weekday             INTEGER NOT NULL,  -- departures, avg Mon–Fri
    dep_weekday_peak_hour   INTEGER NOT NULL,  -- max departures in any 07–09/16–18 hour
    dep_weekday_evening     INTEGER NOT NULL,  -- departures after 20:00
    dep_saturday            INTEGER NOT NULL,
    dep_sunday              INTEGER NOT NULL,
    first_departure         TIME,
    last_departure          TIME,
    headway_median_min      NUMERIC,           -- median gap 06:00–20:00 weekday
    n_routes                INTEGER NOT NULL,
    n_modes                 INTEGER NOT NULL,
    service_class           TEXT NOT NULL,     -- see below
    PRIMARY KEY (stop_key, feed_version_id)
);
```

`service_class` turns the numbers into something a non-analyst can read on a map, which is what the Excel asks for (*"echte Angebotsqualität: Takt, Abend-/Wochenendangebot, Linienvielfalt"*). Proposed bands, to be calibrated against NDS reality before being published:

| class | criterion (weekday) |
|---|---|
| `takt_10` | headway ≤ 10 min, evening service present |
| `takt_20` | headway ≤ 20 min |
| `takt_60` | headway ≤ 60 min |
| `grundversorgung` | ≥ 4 departures/day |
| `minimal` | ≥ 1 departure/day |
| `kein_angebot` | 0 |

**Accessibility crosswalk** — the join that makes GTFS usable at Wahlbezirk level:

```sql
CREATE TABLE core_transit.xw_grid100m_access (
    grid_id_100m        TEXT PRIMARY KEY,
    feed_version_id     TEXT NOT NULL,
    nearest_stop_key    TEXT,
    nearest_stop_m      NUMERIC,
    stops_within_300m   INTEGER NOT NULL,
    stops_within_600m   INTEGER NOT NULL,
    dep_weekday_600m    INTEGER NOT NULL,   -- summed departures of all stops within 600 m
    best_service_class  TEXT NOT NULL
);
```

Start with **straight-line distance from the cell centroid** (`ST_DWithin` on the 3035 centroid — cheap, index-friendly, good enough to ship). Upgrade to walking distance via pgRouting/OSRM only if the straight-line version demonstrably misleads (rivers, rail lines, motorways). Note this as an explicit, documented approximation in the mart's data dictionary; the Excel's own caveat about planned-vs-actual service belongs in the same note.

### 6.5 Rent offers / housing (existing, re-modelled to CDC)

Today `housing.properties` is overwritten in place. Target:

```sql
-- append-only landing, one row per scrape observation
CREATE TABLE raw_immo.offer_snapshot (
    internal_id   TEXT NOT NULL,
    company       TEXT NOT NULL,
    scraped_at    TIMESTAMPTZ NOT NULL,
    payload       JSONB NOT NULL,        -- the source row, verbatim
    PRIMARY KEY (internal_id, scraped_at)
) PARTITION BY RANGE (scraped_at);

-- SCD2: one row per offer per *meaningful* change
CREATE TABLE core_housing.rent_offer (
    offer_version_id  BIGSERIAL,
    internal_id       TEXT NOT NULL,
    company           TEXT NOT NULL,
    address_key       TEXT REFERENCES core_spatial.address(address_key),
    grid_id_100m      TEXT,
    preis             NUMERIC,
    groesse           NUMERIC,
    anzahl_zimmer     NUMERIC,
    eur_per_m2        NUMERIC,
    immo_type         TEXT,
    change_hash       TEXT NOT NULL,     -- md5 over the versioning fields only
    valid_from        TIMESTAMPTZ NOT NULL,
    valid_to          TIMESTAMPTZ NOT NULL DEFAULT 'infinity',
    is_current        BOOLEAN NOT NULL,
    PRIMARY KEY (offer_version_id, valid_from)
) PARTITION BY RANGE (valid_from);
```

**Answering concept-note open decision #3 — which fields trigger a new version:**

| Field | New version? | Rationale |
|---|---|---|
| `preis`, `groesse`, `anzahl_zimmer`, `eur_per_m2` | **yes** | the analytical payload |
| address components | **yes** | changes the spatial identity |
| `immo_type_scraped` | **yes** | reclassification changes cohort membership |
| `last_seen`, `date_scraped`, `synced_at` | no | touch `valid_to` / liveness only |
| description, images, contact, exposé text | no | churns constantly, analytically inert |

`change_hash = md5(preis || groesse || anzahl_zimmer || immo_type || address_key)`. A snapshot whose hash equals the current version's hash extends liveness; a differing hash closes the current version (`valid_to = now()`, `is_current = false`) and inserts a new one. Implemented as a **dbt snapshot** with `strategy='check'` on those columns, so the logic is declarative and testable rather than hand-rolled SQL in `sync_housing_data.py`.

Effect at scale: the concept note's ~180 M snapshot rows over five years compress to ~15 M version rows. Monthly `RANGE` partitions on `valid_from`; `raw_immo.offer_snapshot` partitions dropped after 90 days once the SCD2 table is trusted (keep 12 months during the first year, while the CDC logic is still being validated).

### 6.6 VG250 and Bundestagswahlen (existing, folded in)

- VG250 → `raw_vg250.*` → `core_spatial.admin_unit` (§5.3). The three current `ref_*` tables become compatibility views.
- Wahlkreise → `core_election.wahlkreis` with the same bitemporal shape, replacing the hardcoded `CHECK (election_year IN (2017, 2021, 2025))` with a proper `core_election.election` dimension:

```sql
CREATE TABLE core_election.election (
    election_id    TEXT PRIMARY KEY,      -- 'btw2025', 'ltw_ni2027', 'kw_ni2026_hannover'
    election_type  TEXT NOT NULL,         -- 'bundestag' | 'landtag' | 'kommunal' | 'europa'
    election_date  DATE NOT NULL,
    scope_ars      TEXT,                  -- NULL = federal; ARS for Land/Kommunal scope
    gebietsstand   DATE NOT NULL
);
```

This is required, not cosmetic: Wahlbezirk-level results only exist for Kommunal- and Landtagswahlen in most places, and the current schema cannot represent them at all.

---

## 7. The headline mart: `marts_wahlbezirk.wahlbezirk_profile`

Per the Excel: everything gets summarised to the political working level. This is the table that justifies the whole platform, and it is the acceptance test for the backbone.

**Grain (stated explicitly, as concept note §7 requires): one row per Wahlbezirk per Gebietsstand.**

| Block | Columns (abridged) | Built from |
|---|---|---|
| identity | `wahlbezirk_key`, `ags`, `gemeinde_name`, `wahlbezirk_nr`, `name`, `gebietsstand`, `kreis_name`, `land_name`, `geom`, `area_km2` | `core_spatial.wahlbezirk` + `admin_unit` |
| population | `einwohner`, `einwohner_dichte_km2`, `anteil_unter_18`, `anteil_18_29`, `anteil_30_64`, `anteil_ueber_65`, `durchschnittsalter` | `core_zensus` × `xw_grid100m_wahlbezirk` (`pop_weight`) |
| households | `haushalte`, `durchschn_haushaltsgroesse`, `anteil_einpersonenhh`, `anteil_hh_mit_kindern`, `anteil_alleinerziehend` | Zensus |
| origin | `anteil_auslaender`, `anteil_geburtsland_ausland` | Zensus |
| housing | `wohnungen`, `durchschn_nettokaltmiete_qm`, `mietniveau_perzentil_land`, `eigentuemerquote`, `leerstandsquote`, `durchschn_wohnflaeche_je_person` | Zensus |
| building stock | `gebaeude_wohnen`, `anteil_baujahr_vor_1949`, `anteil_baujahr_ab_2011`, `anteil_fernwaerme`, `anteil_gasheizung`, `anteil_waermepumpe` | Zensus (+ disclosure flags) |
| **ALKIS structure** | `gebaeude_gesamt`, `wohngebaeude`, `gebaeude_dichte_km2`, `bebaute_flaeche_anteil`, `standorte_bildung`, `standorte_gesundheit`, `standorte_soziales`, `standorte_sicherheit`, `standorte_gewerbe`, `naechste_kita_m`, `naechste_schule_m` | `core_building.building` / `.site` |
| **ÖPNV quality** | `anteil_ew_mit_haltestelle_600m`, `beste_service_class`, `abfahrten_werktag_je_1000ew`, `anteil_ew_abendangebot`, `anteil_ew_wochenendangebot`, `linien_erreichbar` | `core_transit` × `xw_grid100m_access`, weighted by cell population |
| rent market | `angebote_letzte_12m`, `median_angebotsmiete_qm`, `angebotsmiete_vs_zensusmiete_pct` | `core_housing.rent_offer` |
| elections | `wahlbeteiligung`, `stimmenanteil_<partei>` per `election_id` — **in a sibling long table**, not columns here | `core_election` |
| quality | `zensus_coverage_pct`, `n_grid_cells`, `pop_weight_total`, `geometry_quality_flag`, `is_disclosure_affected` | crosswalks |

**Election results deliberately live in a sibling table** `marts_wahlbezirk.wahlbezirk_election_result` (grain: one row per Wahlbezirk per election per party), because putting them in the profile would either force one column per party or force one row per election, and both break the profile's grain.

The three quality columns at the end are not optional garnish. A Wahlbezirk that intersects 4 grid cells with 60 % population coverage produces a number that looks identical to one backed by 200 cells at 99 % — and is worth far less. Carrying `pop_weight_total` and `zensus_coverage_pct` into the mart is what stops that difference from disappearing.

**Other marts, same pattern, lower priority:** `marts_socioeconomic.grid_100m_profile` (the raw analytical surface), `marts_infrastructure.gemeinde_versorgung`, `marts_housing.rent_offers_by_month`, `marts_elections.results_by_wahlkreis` (replaces today's ad-hoc queries).

---

## 8. The dbt project, done properly

Promote `tests/dbt/` → `dbt/` at the repository root. It is not a test harness; it is the transformation layer.

```
dbt/
├── dbt_project.yml
├── packages.yml                  # dbt_utils 1.1.1 (+ dbt_expectations optional)
├── profiles.yml.example          # env-var based; real file never committed (already gitignored)
├── macros/
│   ├── generate_schema_name.sql  # see below — required
│   ├── spatial/apportion.sql     # §5.6
│   ├── spatial/weighted_mean.sql
│   └── german/normalize.sql
├── seeds/
│   ├── alkis_gfk_katalog.csv
│   ├── zensus_metric_catalog.csv
│   └── gtfs_route_type.csv
├── snapshots/
│   ├── wahlbezirk_snapshot.sql
│   └── rent_offer_snapshot.sql
├── models/
│   ├── staging/{collector,zensus,vg250,btw,alkis,gtfs,immo}/
│   │       ├── _<source>__sources.yml
│   │       ├── _<source>__models.yml
│   │       └── stg_<source>__<entity>.sql
│   ├── core/{spatial,zensus,building,transit,housing,election}/
│   └── marts/{wahlbezirk,housing,socioeconomic,infrastructure,elections}/
└── tests/                        # singular tests that don't fit generic ones
```

`dbt_project.yml`:

```yaml
name: red_data_platform
profile: red_data_platform
models:
  red_data_platform:
    staging:
      +materialized: view
      collector: {+schema: stg_collector}
      zensus:    {+schema: stg_zensus}
      alkis:     {+schema: stg_alkis}
      gtfs:      {+schema: stg_gtfs}
      immo:      {+schema: stg_immo}
    core:
      +materialized: table
      spatial:  {+schema: core_spatial}
      zensus:   {+schema: core_zensus}
      building: {+schema: core_building}
      transit:  {+schema: core_transit}
      housing:  {+schema: core_housing, +materialized: incremental}
      election: {+schema: core_election}
    marts:
      +materialized: table
      wahlbezirk: {+schema: marts_wahlbezirk}
```

**`generate_schema_name` must be overridden**, or dbt produces `zensus_core_spatial` instead of `core_spatial` — a detail that costs an afternoon if discovered late:

```sql
{% macro generate_schema_name(custom_schema_name, node) -%}
    {%- if custom_schema_name is none -%}{{ target.schema }}
    {%- else -%}{{ custom_schema_name | trim }}{%- endif -%}
{%- endmacro %}
```

**Materialisation policy:** staging = `view` (free, always fresh); core = `table`, except `core_housing.rent_offer` and `core_transit.stop_service_profile` which are `incremental` with `unique_key` and `incremental_strategy='delete+insert'` (partition-friendly); marts = `table`; the 38 M-row grid stays a **source**, not a model — dbt never rebuilds it.

**Test policy — three tiers:**

| Tier | Examples | Severity |
|---|---|---|
| structural | `unique`, `not_null` on every PK; `relationships` on every FK | error |
| spatial | `ST_IsValid(geom)`, `ST_SRID(geom) = 3035`, `not ST_IsEmpty(geom)`; Wahlbezirke within their Gemeinde; crosswalk `sum(area_ratio) ≈ 1` per grid cell | error |
| plausibility | rent per m² in 1–60; `Durchschnittsalter` in 0–120; `sum_ratio` ≥ 0.85; Wahlbeteiligung in 0–1; ÖPNV departures ≥ 0 | warn (error once calibrated) |

First task in this workstream: **delete the three phantom model entries in `tests/dbt/models/schema.yml`** (§2.2 (2)) and replace them with tests against tables that exist. Until `dbt build` runs green once, no other dbt work is meaningful.

---

## 9. Volume, partitioning, retention

Extending the concept note's table with the two new domains:

| Domain | Rows | Size (est.) | Velocity | Design note |
|---|---|---|---|---|
| `core_spatial.grid_100m` | 38.3 M | ~12–15 GB with geometry | static | already loaded; never rebuilt by dbt |
| `core_zensus.*` 100 m | ~2.4–2.8 M × ~17 themes | 3–10 GB | static (next Zensus ~2031) | wide tables, no geometry |
| `core_zensus.*` 1 km / 10 km | 133 k / 1.3 k × 41 | < 1 GB | static | |
| `core_spatial.admin_unit` | ~11 k + history | < 1 GB | yearly | bitemporal |
| `core_spatial.wahlbezirk` | ~66 k per Gebietsstand | ~1 GB | per election | bitemporal |
| **`core_building.building` (NDS)** | **order 4–5 M** ⚠️ estimate — verify against the STAC collection | **2–4 GB** | quarterly cadastre refresh | second-largest geometry asset; partition by AGS-prefix only if a query pattern demands it |
| `core_building.site` | ~100–200 k | small | derived | |
| `raw_gtfs.stop_times` | **5–15 M per feed version** ⚠️ estimate | 1–3 GB per version | monthly refresh | **LIST-partitioned by `feed_version_id`; keep 3, drop the rest** |
| `core_transit.stop` | ~40–60 k | small | monthly | |
| `core_transit.stop_service_profile` | stops × versions ≈ 700 k/yr | small | monthly | the durable asset |
| `core_transit.xw_grid100m_access` | one row per *populated* cell ≈ 2–3 M (NDS subset ≈ 400 k) | small | per feed version | |
| `core_spatial.xw_grid100m_wahlbezirk` | ~3–6 M per Gebietsstand | ~1 GB | per election | the expensive build |
| **`core_housing.rent_offer`** | **~3 M/yr after CDC** (from 10–70 M raw observations) | growing | daily | **monthly RANGE partitions; the only real growth vector** |
| `raw_immo.offer_snapshot` | 10–70 M/yr | large | daily | monthly partitions, dropped after 90 d (12 mo in year 1) |

Total steady-state working set: **well inside a mid-range Hetzner box**, consistent with the concept note's assessment. The two additions that change the picture are ALKIS geometry (a fixed 2–4 GB) and GTFS `stop_times` (bounded by the retention rule, not by time).

**Housekeeping to schedule from day one:** monthly partition creation (a `pg_partman`-style function or a small scheduled DDL job), `VACUUM (ANALYZE)` after each large load, `REINDEX` on the GIST indexes after the ALKIS quarterly refresh, and a `pg_dump --format=custom` of `core_*` + `marts_*` nightly (the `raw_*` layer is reproducible from source and does not need the same retention). `scripts/backup.sh` / `restore.sh` need to be updated for the new schema list.

---

## 10. Access, roles, network

### 10.1 Roles

Replaces `scripts/create_roles.sql` entirely.

```sql
-- loaders: write ONLY to their own raw schema
CREATE ROLE etl_loader LOGIN;
GRANT USAGE ON SCHEMA raw_collector, raw_zensus, raw_alkis, raw_gtfs, raw_immo,
                      raw_vg250, raw_btw TO etl_loader;
GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA raw_collector, raw_zensus, raw_alkis,
                      raw_gtfs, raw_immo, raw_vg250, raw_btw TO etl_loader;
-- deliberately NO update/delete: raw is append-only

-- dbt: owns everything it builds
CREATE ROLE dbt_runner LOGIN;
GRANT USAGE ON SCHEMA raw_* TO dbt_runner;            -- read
GRANT SELECT ON ALL TABLES IN SCHEMA raw_* TO dbt_runner;
GRANT ALL ON SCHEMA stg_*, core_*, marts_* TO dbt_runner;

-- analysts: marts only
CREATE ROLE analyst_ro LOGIN;
GRANT USAGE  ON SCHEMA marts_wahlbezirk, marts_housing, marts_socioeconomic,
                       marts_infrastructure, marts_elections TO analyst_ro;
GRANT SELECT ON ALL TABLES IN SCHEMA marts_wahlbezirk, marts_housing,
                       marts_socioeconomic, marts_infrastructure, marts_elections TO analyst_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE dbt_runner IN SCHEMA marts_wahlbezirk
    GRANT SELECT ON TABLES TO analyst_ro;             -- and per marts schema

ALTER ROLE analyst_ro CONNECTION LIMIT 5;
ALTER ROLE analyst_ro SET statement_timeout = '5min';
ALTER ROLE analyst_ro SET idle_in_transaction_session_timeout = '10min';

-- the collector application keeps its own narrow role
CREATE ROLE app_collector LOGIN;
GRANT USAGE, CREATE ON SCHEMA raw_collector TO app_collector;
```

No human uses a superuser. Passwords come from the environment / a secrets store, never from a committed `.sql` file — the current `create_roles.sql` with `'changeme_app_password'` inline is deleted, not edited.

`ALTER DEFAULT PRIVILEGES` matters more than it looks: without it, every new dbt model is invisible to `analyst_ro` until someone remembers to re-grant. Set it **for role `dbt_runner`**, since dbt is what creates the tables.

### 10.2 Network

1. **Stop publishing the port on all interfaces.** In `docker-compose.yml`:
   ```yaml
   ports:
     - "127.0.0.1:${POSTGRES_PORT:-5432}:5432"   # plus the NetBird interface address
   ```
2. Clients (psql, DBeaver, QGIS, dbt, notebooks) reach the real host and port **over NetBird**. No SSH tunnels in `profiles.yml`, no `localhost:5433` indirection.
3. `pg_hba.conf` restricted to the `docker0` subnet and the NetBird mesh subnet; default-deny host firewall except 22/80/443.
4. Verify once, and add it to the deployment checklist: `ss -tlnp | grep 5432` must show `127.0.0.1` / `172.17.0.1` / the mesh address — **never `0.0.0.0`**.
5. SSH port-forwarding stays documented as the fallback for when the mesh is unavailable.

### 10.3 The contract with data scientists

- Analysts query **`marts_*` only**, as `analyst_ro`. `raw_*` and `stg_*` change without notice; `core_*` is readable on request but not guaranteed stable.
- Every mart ships a **grain statement** and a **data dictionary** — generated from dbt `description:` fields via `dbt docs generate`, published as static HTML behind NetBird.
- Marts are **wide and denormalised**, not star schemas: the consumers are pandas / polars / geopandas / sklearn, which want one frame.
- Every mart with apportioned values carries its quality columns (§7). A number without its coverage is not shipped.

---

## 11. Repository layout after the refactor

```
red_data_database/
├── docker/
│   ├── init/               01_extensions (postgis, unaccent, pg_trgm, btree_gist)
│   │                       02_schemas    (all four families, empty)
│   │                       03_roles      (§10.1, passwords from env)
│   └── photon/             self-hosted geocoder service
├── migrations/             ← numbered, forward-only, applied by a runner (§13.3)
│   └── 0001_..._create_core_spatial.sql
├── etl/
│   ├── loaders/            load_zensus, load_grids, load_vg250, load_btw,
│   │                       load_wahlbezirke, load_alkis, load_gtfs, sync_immo
│   ├── normalize/          address.py, german.py  (lifted from utils/geocoding)
│   ├── geocode/            photon.py, nominatim.py, cascade.py, cache.py
│   └── util/               db.py, logging.py, cli.py
├── dbt/                    ← §8 (moved from tests/dbt)
├── tests/
│   ├── unit/               pytest: address parsing, grid_id arithmetic, CDC hashing
│   └── integration/        pytest against a throwaway PostGIS container
├── docs/
│   ├── architecture/       this plan, once accepted
│   ├── sources/            one page per source (provenance, licence, refresh, caveats)
│   ├── runbooks/           deployment, backup/restore, incident, geocoder rebuild
│   └── future_dev/         proposals not yet accepted
├── notebooks/
└── README.md               ← cut to ~150 lines: what this is, how to connect, where the docs are
```

`Implementation_notes/` is folded into `docs/` (and removed from `.gitignore`, which currently contradicts the tracked files). `analysis/lwu_statistics/` becomes a dbt model in `core_housing` + `marts_housing`; the Python script is kept as a reference implementation until the SQL version reproduces its numbers to within a documented tolerance.

---

## 12. Migration plan — the database is populated, so this is surgery, not construction

The 38 M-row grid and ~120 fact tables must not be reloaded. Every step below is designed to be reversible and to keep existing notebooks working.

### Phase 0 — Safety net (0.5–1.5 d)
- Full `pg_dump` of the current database, restore-tested into a scratch container.
- Inventory script: every table, row count, size, last write. Committed as `docs/architecture/BASELINE_INVENTORY.md`.
- Verify the grid-id convention question (§2.2 (4)) on a sample. **This gates Phase 2.**
- **Postgres 15 → 16 upgrade** (`postgis/postgis:16-3.4`), done here while the schema is still simple: dump/restore into a fresh volume, verify PostGIS version and every check constraint, keep the 15 volume until the 16 instance has served a full week. If the upgrade window is not available, everything in this plan still works on 15 — treat it as deferred, not cancelled.

### Phase 1 — Layering, no data movement (1–2 d)
- Create all schemas.
- `ALTER TABLE zensus.fact_zensus_* SET SCHEMA raw_zensus;` — a catalogue update, not a data copy; instant even at 38 M rows.
- Immediately recreate `zensus.fact_zensus_*` as **views** over the new location, so every existing notebook, `analysis/` script and `tests/sql/` query keeps working. Add a `COMMENT` on each view: `DEPRECATED — use core_zensus.*, removed after <date>`.
- Same for `ref_grid_*` → `core_spatial.grid_*`, `ref_municipality`/`ref_county`/`ref_federal_state` → `core_spatial.admin_unit` (views reproduce the old three-table shape).
- Get `dbt build` green on a trivial project (one staging view, one test). **This is the phase gate.**

### Phase 2 — Address + geocoder (3–5 d) — *concept note build order step 1*
- Photon container; run the bake-off; write `GEOCODER_BAKEOFF.md`.
- `etl/normalize/address.py` with unit tests over a fixture of real addresses.
- Build `core_spatial.address` from `housing.properties` (~15 k) first — small, already geocoded, so the cascade can be validated by comparing against the existing coordinates. Any address that moves more than 100 m is reviewed by hand.
- Backfill LWU property addresses and the collector's Gemeinde data.

### Phase 3 — Backbone + crosswalks (4–6 d) — *build order step 2*
- `admin_unit` bitemporal load from VG250 with the `EXCLUDE` constraint.
- `grid_id_100m()` function + full-table validation test.
- `wahlbezirk` ingest for whatever Kommunen the collector currently covers, plus the snapshot.
- `xw_grid100m_wahlbezirk` and `xw_grid100m_admin`, with the `sum(area_ratio) ≈ 1` test.
- Port `calculate_lwu_weighted_stats.py` to dbt macros and prove the SQL reproduces the 5,468-row Python result. **Numeric agreement here is the acceptance test for the whole apportionment layer.**

### Phase 4 — Vertical slice (5–8 d) — *build order step 3*
`raw_immo.offer_snapshot` → SCD2 `core_housing.rent_offer` → `address_key` → `grid_id_100m` → `marts_housing.rent_offers_by_month` and the housing block of `wahlbezirk_profile`. Rent offers are the hardest path (volume, CDC, entity resolution, partitioning) — proving the spine on the worst case first is the point.

### Phase 5 — New sources (8–12 d)
- **ALKIS** (4–6 d): STAC loader, GFK catalogue seed, `building` + `site`, tier-1 geocoding override, the ALKIS block of the profile.
- **GTFS** (4–6 d): feed loader with versioning, `stop`, `stop_service_profile`, `xw_grid100m_access`, service-class calibration, the ÖPNV block of the profile.

These two are independent and can run in parallel if there are two people.

### Phase 6 — Ship it (3–4 d)
- `marts_wahlbezirk.wahlbezirk_profile` complete.
- Roles, NetBird verification, `dbt docs` published.
- Hand to the first real user; fix what they hit in the first week.

### Phase 7 — Decommission (1–2 d, ≥ 4 weeks later)
Drop the compatibility views once telemetry (`pg_stat_user_tables` on the views) shows zero reads for a month. Delete `scripts/create_roles.sql`, the old `analysis/` script, and the stale docs.

**Total: roughly 5–7 working weeks for one person**, with Phases 2–4 carrying essentially all of the risk.

---

## 13. Cross-cutting concerns

### 13.1 Orchestration
The concept note assumes an existing APScheduler worker; this repo currently uses **cron** (`scripts/setup_housing_sync_cron.sh`). Either is fine — dbt computes its own DAG, so all the scheduler must do is run things in the right coarse order:

```
02:00  loaders: sync_immo (daily), wahlbezirke (on change)
03:00  dbt seed && dbt snapshot && dbt build --fail-fast
04:00  on failure → notify;  on success → refresh dbt docs
weekly gtfs feed check;  quarterly alkis refresh;  yearly vg250
```

Recommendation: **systemd timers** over cron for the loaders (better logging, dependency ordering, `OnFailure=` hooks), with a single `red-data-build.service` that runs the dbt sequence. Do not introduce Airflow/Dagster — one project does not justify it, and the concept note is right that a scheduler is all that is needed.

### 13.2 CI
GitHub Actions on every PR: `ruff` + `black --check`, `pytest tests/unit`, `dbt parse` + `dbt compile` (catches broken refs without a database), and `sqlfluff lint` on `dbt/models`. Nightly on a schedule: spin up a PostGIS container, load fixtures, `dbt build`, run `tests/integration`. A PR that breaks `dbt parse` never merges.

### 13.3 Schema migrations
`docker/init/*.sql` only runs on an empty volume, so it cannot evolve a live database. Adopt a numbered, forward-only migration runner — **sqitch** or a 60-line Python runner with a `schema_migrations` table is enough; skip Alembic (there are no ORM models). Rule: **any DDL against `raw_*`, and any change to a table dbt does not own, is a migration file.** Everything dbt owns is recreated by `dbt build` and needs no migration.

### 13.4 Data quality beyond dbt tests
- **Freshness**: `dbt source freshness` on every raw table with a `loaded_at`; a source that has not been refreshed within its expected interval fails the build.
- **Row-count deltas**: a warn if any core table changes by more than ±10 % between builds — the cheapest detector of a truncated source file.
- **Geocoding drift**: a weekly report of addresses whose resolved coordinates moved between geocoder runs. The concept note's central failure mode (project A and project B disagreeing about which Gemeinde a building is in) is *detectable*, and this is the detector.
- **Disclosure control**: `sum_ratio` distribution monitored per Zensus theme; a shift means the source changed, not the data.

### 13.5 Licensing and provenance
Each source carries different terms (dl-de/by-2-0 for BKG/LGLN/Destatis products, ODbL for OSM-derived geocoding, feed-specific terms for GTFS). One page per source under `docs/sources/`, and an `attribution` column in the source registry, so any published map can generate its attribution line automatically. This is cheap now and painful later.

---

## 14. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Wahlbezirk geometry coverage stays sparse | the headline mart is patchy | ship the coverage mart from day one; make gaps visible rather than interpolated; the profile is still useful per-Gemeinde |
| Grid-id convention turns out to be non-standard (§2.2 (4)) | future Zensus deliveries won't join | resolve in Phase 0; carrying both ids costs one column |
| Geocoder disagreement between Photon and ALKIS | duplicate address identities | ALKIS wins by construction (tier 1); drift report catches the rest |
| `xw_grid100m_wahlbezirk` build too slow at NDS scale | Phase 3 stalls | bbox pre-filter + `ST_Subdivide` + incremental per Gebietsstand; fall back to 1 km grid for the first iteration |
| ALKIS GFK codes mismapped | social-infrastructure counts silently wrong | catalogue as a seed with an error-severity coverage test; spot-check 20 known sites |
| GTFS `service_class` bands miscalibrated for rural NDS | the map says "kein Angebot" where a school bus runs | calibrate against 10 known stops before publishing; band thresholds live in a seed, not in SQL |
| Rent-offer CDC drops a change we later want | irrecoverable history loss | keep `raw_immo.offer_snapshot` for 12 months in year 1, not 90 days |
| Refactor breaks existing notebooks | trust lost early | compatibility views in Phase 1, 4-week deprecation window, nobody's query breaks without warning |
| Scope creep into a "do everything" platform | never ships | the four schema families are a hard boundary; new domains reuse the spine or wait |

---

## 15. What this plan explicitly does *not* do

- No lakehouse, no object storage, no Iceberg/Delta, no Trino. Revisit when **two** of the concept note's §9 criteria hold: a single table > 500 M rows, working set > RAM on the largest sensible Hetzner box, > 5 concurrent heavy analytical users, genuinely large new ingest (mobility, full ALKIS for Germany, rasters), multi-engine ACID, or regulatory time-travel beyond `dbt snapshot`. Check yearly.
- No BI tool. Notebooks + QGIS first; revisit once there is a non-technical user who actually asks (concept note open decision #5).
- No realtime ÖPNV (GTFS-RT). The Excel's caveat is acknowledged and documented, not solved.
- No walking-network routing in v1 — straight-line accessibility, documented as an approximation.
- No Germany-wide ALKIS. Niedersachsen only, because that is what the Excel names and what LGLN publishes on this endpoint.

---

## 16. Concept-note open decisions, answered

| # | Question | Answer here |
|---|---|---|
| 1 | Own repo, or this one? | **This one** (D1). It holds the grid and the census; the collector stays a separate source. Rename the repo's *purpose* in the README, not its URL. |
| 2 | Photon or Nominatim? | **Photon, self-hosted, as primary**; Nominatim as fallback; ALKIS as authority where available. Bake-off still required (Phase 2) and its result is binding. |
| 3 | Rent-offer CDC granularity | **Price, size, rooms, type, address** version; everything else touches liveness only (§6.5). |
| 4 | Collector Postgres vs platform Postgres | **Same instance, separate schemas** (`raw_collector`). Two instances buy isolation we do not need and cost an ETL hop we would have to maintain. Revisit if the collector's write load ever affects analytical queries. |
| 5 | BI tool? | **Not yet.** `dbt docs` + notebooks + QGIS. Revisit when a non-technical user asks twice. |
| 6 | First concrete `core_*` schemas | **Proposed in §4.1 and §5**, to be frozen at the end of Phase 3 — after the address + grid slice exists in real columns, exactly as the concept note requires. |

### Decisions still needed from Lutz before Phase 1 starts

- **O1** — Is Niedersachsen the target region for v1, or is the platform Germany-wide from the start with NDS as the only ALKIS/GTFS region? (Affects crosswalk build cost and the grid subset.)
- **O2** — Which Wahlbezirk Gebietsstände does the collector actually hold today, and for how many Kommunen? (Determines whether Phase 3 has real input.)
- **O3** — Is Berlin/LWU still an active workstream? If yes it stays a first-class domain; if it was a one-off study, it becomes an archived mart.
- **O4** — Grid-id convention (§2.2 (4)): keep the centre-point ids as the key and add the official INSPIRE id as an alias, or migrate the key. Recommendation: **keep the current key, add the alias** — a key migration touches 38 M + ~120 tables for no analytical gain.
- **O5** — Budget/box for the Photon container (≈ 10 GB disk, 4 GB RAM) on the existing host, or a separate one?
- **O6** — Who is the first real consumer of `wahlbezirk_profile`, and which five columns do they actually need? Phase 6 should be shaped by that answer, not by this table's full column list.

---

## 17. Build order (condensed)

1. **Canonical address + self-hosted geocoder.** Everything depends on consistent locations, and retrofitting geocoding across domains is the failure mode this whole design exists to prevent.
2. **Spatial grains + admin/Wahlbezirk layers + crosswalks**, with validity where boundaries move.
3. **One vertical slice end to end** — rent offers, because it is the hardest: `raw_immo` → `stg_immo` → `core_spatial.address` → `core_housing.rent_offer` → `marts_housing`.
4. **dbt tests as release gates**, scheduled by the existing worker.
5. **Data dictionary + the three roles, reachable over NetBird**, handed to whoever uses it first.
6. **Backfill the remaining domains onto the same spine** — ALKIS, GTFS, elections, Zensus themes.

Steps 1–3 are the whole risk. Everything after is repetition.

---

## Appendix A — Excel source → target tables

| Excel source | raw | staging | core | marts |
|---|---|---|---|---|
| Wahlbezirksgeometrien | `raw_collector.wahlbezirk_import` | `stg_collector__wahlbezirke` | `core_spatial.wahlbezirk`, `xw_grid100m_wahlbezirk`, `xw_wahlbezirk_wahlbezirk` | `marts_wahlbezirk.wahlbezirk_profile`, `.coverage_by_gemeinde` |
| Zensus 2022 | `raw_zensus.fact_zensus_{100m,1km,10km}_*` | `stg_zensus__<dataset>` | `core_zensus.grid_100m_<theme>`, `metric_catalog` | all marts (the demographic backbone) |
| ALKIS Hausumringe NDS | `raw_alkis.hausumringe` | `stg_alkis__hausumringe` | `core_building.building`, `.site`, `gfk_katalog` | `marts_infrastructure.*`, ALKIS block of the profile |
| GTFS ÖPNV NDS/HB | `raw_gtfs.{feed_version,stops,routes,trips,stop_times,calendar,…}` | `stg_gtfs__*` | `core_transit.stop`, `.stop_service_profile`, `.xw_grid100m_access` | `marts_infrastructure.*`, ÖPNV block of the profile |
| *(not in Excel)* housing scraper | `raw_immo.offer_snapshot` | `stg_immo__offers` | `core_housing.rent_offer` | `marts_housing.rent_offers_by_month` |
| *(not in Excel)* VG250 | `raw_vg250.*` | `stg_vg250__*` | `core_spatial.admin_unit` | all marts (admin labels) |
| *(not in Excel)* Bundestagswahlen | `raw_btw.*` | `stg_btw__*` | `core_election.election`, `.wahlkreis`, `.result` | `marts_elections.results_by_wahlkreis` |

## Appendix B — Existing → target object map

| Today | Tomorrow | Method |
|---|---|---|
| `zensus.ref_grid_{100m,1km,10km}` | `core_spatial.grid_{100m,1km,10km}` | `SET SCHEMA` + compat view |
| `zensus.fact_zensus_*` (~120 tables) | `raw_zensus.*` → `core_zensus.*` | `SET SCHEMA` + compat views + dbt models for used themes |
| `zensus.ref_federal_state` / `ref_county` / `ref_municipality` | `core_spatial.admin_unit` (one bitemporal table) | reload from VG250 + three compat views |
| `zensus.ref_electoral_district` | `core_election.wahlkreis` + `core_election.election` | reload, drop the hardcoded year CHECK |
| `zensus.fact_election_structural_data` | `core_election.wahlkreis_structural` | `SET SCHEMA` |
| `zensus.ref_lwu_properties` | `core_housing.lwu_property` | `SET SCHEMA` |
| `analytics.fact_lwu_weighted_stats` | `marts_housing.lwu_property_profile` | rebuilt in dbt via the apportionment macros; Python script kept as reference until numbers match |
| `analytics.view_lwu_stats_geo` | dropped | the mart carries `geom` |
| `housing.properties` | `raw_immo.offer_snapshot` + `core_housing.rent_offer` | re-modelled to SCD2; current state seeds the first version row |
| `housing.geocoding_cache` | `core_spatial.geocode_cache` | rekeyed on the normalised address key + geocoder |
| `tests/dbt/` | `dbt/` | moved, phantom models deleted, real models added |
| `scripts/create_roles.sql` | `docker/init/03_roles.sql` | rewritten per §10.1, secrets out of the file |

## Appendix C — Glossary

**AGS** Amtlicher Gemeindeschlüssel (8-digit municipality key) · **ALKIS** Amtliches Liegenschaftskatasterinformationssystem · **ARS** Amtlicher Regionalschlüssel (12-digit hierarchical key) · **Dasymetric** apportionment weighted by a proxy for the real distribution (here: population) rather than by area · **Gebietsstand** the territorial state a boundary set refers to · **GFK** Gebäudefunktion, ALKIS building-function code · **GTFS** General Transit Feed Specification · **Hausumring** building footprint polygon · **INSPIRE grid** the EU-standard EPSG:3035 raster this database is built on · **SCD2** slowly-changing dimension type 2: a new row per change, with validity ranges · **Stimmbezirk / Wahlbezirk** the smallest electoral reporting unit · **Wahlkreis** federal constituency (299 nationwide; far coarser than a Wahlbezirk)
