# AGENTS.md — brownfieldSites

This is the authoritative project and agent-instruction file for this repository. `CLAUDE.md` is a compatibility pointer only.

## Project Overview

**brownfieldSites** is a Python command-line tool that fetches environmental and industrial site data for Washington, Montana, and Idaho — toxic cleanup sites, mines, hazardous mineral zones, landfills, and broadcast towers — and generates a KML file for visualization in Google Earth.

- Repo: https://github.com/rustytek/brownfieldSites
- License: MIT (see `LICENSE`)
- Language: Python 3 (stdlib + `requests`, `pandas`, `simplekml`, `lxml`)
- No tests, no CI, no packaging metadata (no `setup.py`/`pyproject.toml`). This is a small personal utility, not a distributable product.

## Architecture / Layout

```
main.py                  Entry point: interactive prompt, filtering logic, output naming
src/
  __init__.py            (empty package marker)
  data_fetchers.py       All external API fetchers + zip/county lookup helpers
  kml_generator.py       KML construction: folders, icons, radius circles, polygons
debug_*.py, probe_*.py   Ad-hoc one-off scripts written during development to inspect
                         raw API responses; reference material, NOT part of the pipeline
user_script.py           Legacy reference implementation, almost entirely commented out; unused
requirements.txt         requests, pandas, simplekml, lxml
output/                  Created at runtime; holds generated toxMap[...].kml files (*.kml gitignored)
```

### Data flow

1. `main.py` prompts for a zip code or county name (single `input()`, no CLI args).
2. Zip codes are resolved to state/city/lat/lon via Zippopotam.us (`get_location_details`). WA zips are additionally expanded to their county via the WA Ecology API (`get_county_for_zip`), switching the search to county mode.
3. `fetch_all_data(search_term, is_zip, state, lat, lon)` in `data_fetchers.py` fans out to state-specific and federal sources:
   - Toxic sites: WA Ecology cleanup search (WA only), EPA TRI basic data CSV (all three states), Idaho DEQ PCI + landfills (ID only).
   - Mines: WA DNR active surface mines + inactive/abandoned mine lands (WA), MT MBMG (MT), ID IGS (ID). MT/ID mine queries use bounding-box geometry parameters when lat/lon are known.
   - Hazardous minerals: WA DNR MapServer layers 14–21 (points and polygons; WA only).
   - Broadcast towers: a single national HIFLD GeoJSON download, filtered locally.
   - Transmission lines: **disabled** (function returns `[]` per user request).
   - EPA Superfund / RCRA: **empty stubs** returning `[]`.
4. `main.py` filters: WA Ecology is pre-filtered server-side; EPA TRI by exact/prefix zip or county name or ±0.15° proximity box; everything else by county name or the same proximity box around the search center.
5. `generate_kml(...)` in `kml_generator.py` writes `output/toxMap[<search term>].kml` with folders per category, color-coded icons, 1-mile radius polygons (in toggleable "Radius Circles" sub-folders), and polygon geometry for hazardous-mineral zones.

### Key conventions in the data model

- Every fetched item is a plain dict with at least `name`, `lat`, `lon`, `source`, `url`, `details`; toxic sites add `address`/`city`/`county`/`zip`/`rank`; hazardous-mineral polygons add `rings` and `geom_type`.
- County names are normalized to UPPERCASE for matching; matching is substring-based (`target in value`), which is intentionally loose.
- Coordinates are WGS84 lat/lon (`outSR=4326` is requested for ArcGIS sources). WA DNR active mines must use the `LATITUDE`/`LONGITUDE` attribute fields — the geometry x/y are in a projected CRS, not lat/lon. Do not "fix" this by consuming geometry x/y directly.

## Build / Test / Verification Commands

There is no build step and no test suite. Setup and verification:

```bash
python -m venv venv && source venv/bin/activate   # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
python -m compileall main.py src                   # syntax smoke check
python main.py                                     # manual run; enter e.g. 99021 or Spokane
```

Manual verification procedure:
1. Run `python main.py` with zip `99021` (WA) — expect non-zero counts for WA Ecology sites, TRI facilities, mines, and towers.
2. Run with county `Spokane` — expect county-level results.
3. Open `output/toxMap[...].kml` in Google Earth and confirm placemarks, radius circles, and folder structure render.
4. Watch console logs (INFO level): each fetcher logs its record count; a count of 0 with an error line means that API is down or changed.

When an upstream API changes shape, inspect the raw response first — the `debug_*.py`/`probe_*.py` scripts show the established pattern (small standalone script hitting one endpoint and printing keys/sample records). Prefer writing a new probe over guessing at parser fixes.

## Important Conventions and Constraints

- **Do not add features that change the interactive single-prompt model without user sign-off** — no CLI args, batch mode, or scheduling exist by design so far.
- **Do not re-enable `fetch_transmission_lines()` or implement the Superfund/RCRA stubs** without an explicit request; they are deliberately inert.
- **Proximity filtering is approximate by design** — a ±0.15° lat/lon box (~10 miles). If asked to improve accuracy, use great-circle distance, but treat that as a behavior change to flag for the user.
- **Dependencies are unpinned** in `requirements.txt`. Do not add heavy dependencies; the tool is intentionally lightweight.
- **No network mocking exists.** Any test you write must either be offline-pure (e.g., KML generation, filtering) or clearly marked as a live-network smoke test.
- **KML output filenames** include the raw search term (sanitized to alphanumerics/spaces/underscores): `output/toxMap[<term>].kml`. Preserve this pattern; other tooling/docs may reference it.
- The script does **not** auto-open the KML file. An older README claimed it did — that was inaccurate.
- **Known latent bug**: `fetch_wa_dnr_mines()` references `json.loads` in a fallback branch but `json` is not imported in `data_fetchers.py`. The primary `response.json()` path normally succeeds; if you touch that function, add the import.

## Operational / Safety / Privacy Notes

- **Public data only** — all sources are public government/open-data APIs; no credentials or API keys are used or needed. Never commit secrets; `.env` is gitignored but nothing should require it.
- **Zippopotam.us is queried over plain HTTP** (`http://api.zippopotam.us/us/<zip>`) — be aware zip codes are transmitted unencrypted; this is low-sensitivity public data, but do not add any personal data to these requests.
- **The broadcast towers fetcher sends a browser-like User-Agent** — required because the ArcGIS endpoint rejects the default `python-requests` UA with a 400. Preserve it.
- **Be a good API citizen**: the tool downloads the full national tower dataset and full EPA TRI state CSVs on every run. Do not add loops or automation that multiply request volume; if caching is requested, implement it deliberately.
- **Output is not regulatory-grade**: never present generated maps as authoritative environmental assessments. Data completeness depends entirely on upstream agencies, and filtering is approximate.
- **Do not commit generated artifacts**: `*.kml`, `*.log`, `venv/`, and `__pycache__/` are gitignored — keep it that way.
- **Do not commit or push as part of routine doc/code edits unless the user asks** — this workspace is managed through a central parent-repo workflow.

## Agent Quick Reference

| Task | Where |
|------|-------|
| Add/modify a data source | `src/data_fetchers.py` (new `fetch_*` + wire into `fetch_all_data`) |
| Change filtering behavior | `main.py` (sites/towers/mines/haz-minerals filter blocks) |
| Change map appearance | `src/kml_generator.py` |
| Inspect a broken upstream API | copy a `debug_*`/`probe_*` script as a template |
| Verify changes | `python -m compileall main.py src` + manual run per above |
