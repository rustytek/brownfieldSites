# Brownfield Sites & ToxMap Scraper

A Python command-line tool that fetches environmental and industrial site data for Washington, Montana, and Idaho — toxic cleanup sites, mines, hazardous mineral zones, landfills, and broadcast towers — and generates a KML file for visualization in Google Earth.

## Capabilities

*   **Multi-state support**: Washington (WA), Montana (MT), and Idaho (ID).
*   **Data aggregation** from live public APIs:
    *   **WA Ecology cleanup sites** — status, hazard rank, and contaminants by medium (groundwater, soil, air, etc.).
    *   **EPA TRI (Toxic Release Inventory)** — facility data for any of the three states.
    *   **WA DNR active surface mine permits** and **inactive/abandoned mine lands (IAML)**.
    *   **WA DNR hazardous minerals** — mercury, asbestos, arsenic, radon locations, plus asbestos-bearing-rock and uranium-bearing-rock polygons.
    *   **Montana Bureau of Mines and Geology (MBMG)** mines.
    *   **Idaho Geological Survey (IGS)** mines and prospects.
    *   **Idaho DEQ** Potential Contaminants Inventory (PCI) sites and landfills.
    *   **Broadcast towers** from HIFLD/ArcGIS open data (national dataset, filtered locally by proximity).
*   **Two search modes** (interactive prompt):
    *   **Zip code** — resolved to state/city/lat/lon via Zippopotam.us; WA zips are expanded to their county for full coverage.
    *   **County name** — matched against county fields in each dataset.
*   **Proximity filtering** — mines, towers, and other items are filtered to a fixed bounding box of ±0.15° latitude/longitude (roughly 10 miles, not distance-corrected) around the search center.
*   **KML generation** with:
    *   Separate folders for toxic sites, broadcast towers, mines, resource-protection wells, and hazardous minerals.
    *   Color-coded icons by WA Ecology hazard rank and by data source.
    *   1-mile radius circles around toxic sites and mines (in toggleable sub-folders).
    *   Polygon rendering for hazardous-mineral zones, with a centroid pin.
    *   Links back to the source data in each placemark description.

## Limitations / Non-goals

*   **Interactive only** — input is a single `input()` prompt; there are no CLI arguments, no batch mode, and no scheduling.
*   **No automatic opening of output** — the script writes the KML file and prints its path; it does not launch Google Earth.
*   **Fixed proximity approximation** — filtering uses a lat/lon degree box (±0.15°), not a true great-circle distance, so coverage varies with latitude.
*   **WA-only county expansion** — zip-to-county expansion is implemented only for Washington (via the WA Ecology API). MT/ID zip searches fall back to proximity filtering.
*   **Disabled/stub data sources** — transmission-line fetching exists in the code but is deliberately disabled; EPA Superfund and RCRA fetchers are empty stubs that return nothing.
*   **Live API dependency** — every run depends on external state/federal services being up and unchanged; failures are logged and that source is silently skipped (returns empty).
*   **No caching** — datasets (including the large national broadcast-tower GeoJSON) are re-downloaded on every run.
*   **No tests** — there is no automated test suite; the `debug_*.py` and `probe_*.py` scripts are ad-hoc API exploration helpers, not tests.
*   **Not a regulatory or safety product** — output is a visualization convenience over public data; it is not validated for accuracy or completeness and must not be used for remediation, purchasing, or safety decisions.

## Installation

Requires Python 3 (3.9+ recommended).

```bash
git clone https://github.com/rustytek/brownfieldSites.git
cd brownfieldSites
python -m venv venv
source venv/bin/activate    # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
```

Dependencies: `requests`, `pandas`, `simplekml`, `lxml`.

## Usage

```bash
python main.py
```

At the prompt, enter a **zip code** (e.g., `99021`, `59601`) or a **county name** (e.g., `Spokane`, `Lewis and Clark`). The script will:

1. Resolve the location and state.
2. Fetch data from the relevant state and federal APIs.
3. Filter results to the search area.
4. Write a KML file to `output/toxMap[<search term>].kml` (e.g., `output/toxMap[Spokane].kml`).

Open the KML file manually in Google Earth (or any KML viewer).

## Outputs

*   `output/toxMap[<search term>].kml` — the generated map. `*.kml` files are gitignored.
*   Console logging (INFO level) showing per-source record counts and errors.

## Repository Layout

*   `main.py` — entry point: prompt, orchestration, filtering, output.
*   `src/data_fetchers.py` — all API fetchers and the zip/county lookup helpers.
*   `src/kml_generator.py` — KML construction (folders, icons, radius circles, polygons).
*   `debug_*.py`, `probe_*.py` — ad-hoc scripts used during development to inspect API responses; kept for reference, not part of the pipeline.
*   `user_script.py` — legacy reference implementation, almost entirely commented out; not used.

## Development / Verification Notes

*   There are no automated tests. Verification is manual: run `python main.py` for a known zip (e.g., `99021`) and a known county (e.g., `Spokane`), confirm non-zero result counts in the console output, and open the generated KML in Google Earth to inspect placemarks.
*   A `python -m compileall main.py src` syntax check is a cheap smoke test after edits.
*   Known latent issue: `fetch_wa_dnr_mines()` in `src/data_fetchers.py` references `json` in a fallback branch without importing it; the primary `response.json()` path normally succeeds, so the bug only surfaces if that parse fails.
*   External APIs change without notice; when a source stops returning data, use the `debug_*`/`probe_*` scripts (or write a new one) to inspect the raw response before changing parser logic.

## License

[MIT License](LICENSE)
