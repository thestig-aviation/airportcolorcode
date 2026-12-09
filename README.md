# Airport Color Code Map

Generate and publish a color-coded TAF map for airports using data from https://aviation.met.no.

## Capabilities

### Data pipeline

- Fetches all available TAF locations from the MET Aviation API.
- Parses each airport's IWXXM payload into a list of **`ForecastPeriod`** records, one per `MeteorologicalAerodromeForecast` element (base, TEMPO, BECMG, PROB…). Each period carries:
	- time bounds (`begin` / `end`)
	- change type (`BASE`, `TEMPORARY_FLUCTUATIONS`, `BECOMING`, …)
	- prevailing visibility and cloud ceiling (ft)
	- CAVOK flag
	- colour state (`BLU` … `RED`) and numeric **rank** (0 = RED … 6 = BLU)
	- convective flags: `has_ts`, `has_cb`, `has_tcu`
- Extracts the TAF **`validPeriod`** (`beginPosition` / `endPosition`) from the IWXXM XML per airport. This is used by the time slider to determine when a dot should appear gray.
- **BECMG base-splitting** (always active): when a BECMG period carries explicit visibility or ceiling data, the enclosing BASE period is split at `becmg.end` — the pre-transition segment retains the original BASE conditions and a synthetic post-transition segment inherits the BECMG's conditions. Wind-only BECMGs (no vis, no ceiling, not CAVOK) are excluded from splitting and from worst/best rank computation so they cannot artificially inflate the colour state to BLU.
- Derives **worst** and **best** forecast conditions by comparing ranks across weather-bearing periods only (periods with explicit vis/ceiling/CAVOK):
	- worst = `min(rank)` → inner filled dot colour
	- best = `max(rank)` → outer ring colour

### Colour state thresholds

Calculates UK/European colour state from a **table-driven** threshold lookup (`_COLOUR_STATE_THRESHOLDS`):

| State | Ceiling | Visibility |
|-------|---------|------------|
| `BLU` | ≥ 2500 ft | ≥ 8 km |
| `WHT` | < 2500 ft | < 8 km |
| `GRN` | < 1500 ft | < 5 km |
| `YLO1` | < 700 ft | < 3.7 km |
| `YLO2` | < 500 ft | < 2.5 km |
| `AMB` | < 300 ft | < 1.6 km |
| `RED` | < 200 ft | < 0.8 km |

### example: freezing rain in iwwxm:
```bash
<iwxxm:changeForecast>
  <iwxxm:MeteorologicalAerodromeForecast changeIndicator="PROBABILITY_30_TEMPORARY_FLUCTUATIONS" cloudAndVisibilityOK="false" gml:id="uuid.f24aeb38-1aec-4a25-b773-f95d6d5e142d">
    <iwxxm:phenomenonTime>
      <gml:TimePeriod gml:id="uuid.60ca907f-1e48-4967-b506-994fac526f0a">
        <gml:beginPosition>2026-12-09T05:00:00Z</gml:beginPosition>
        <gml:endPosition>2026-12-09T12:00:00Z</gml:endPosition>
      </gml:TimePeriod>
    </iwxxm:phenomenonTime>
    <iwxxm:weather xlink:href="http://codes.wmo.int/306/4678/-FZRA"/>
  </iwxxm:MeteorologicalAerodromeForecast>
</iwxxm:changeForecast>
```

### Map

- Renders an interactive Folium map with:
	- **Concentric circle markers** per airport (all markers always present; JS controls colour and opacity via the time slider):
		- Inner filled circle (radius 10, class `airport-worst`): worst forecast state colour for the selected window
		- Outer ring (radius 16, weight 5, class `airport-best`): best forecast state colour; hidden (`opacity: 0`) when the dot is gray
		- **Gray inner dot** when the selected time window extends outside the airport's TAF `validPeriod` (i.e. any part of the window is before `beginPosition` or after `endPosition`). Tooltip changes to `Selected time period outside of forecast bounds`.
	- tooltip: `ICAO: <worst state> / <best state>`
	- popup: issue time, worst state, best state, ceiling and visibility
	- CAVOK-aware popup display
	- human-friendly unavailable reason in popup
	- persistent ICAO labels
	- **Convective overlays**: all three symbol types (TS, CB, TCU) are rendered per airport that has any convective in its TAF, each with its own class (`airport-convective-ts`, `airport-convective-cb`, `airport-convective-tcu`). JS shows at most one (priority TS > CB > TCU) based on which periods overlap the selected time window. All convective symbols are hidden when the dot is gray.
	- **Legend** with colour-state reference, inner fill / outer ring explainer, and **checkboxes** to toggle worst dot, best ring, and convective overlays independently (checkbox state persists in `localStorage`). Collapses automatically on mobile.

### Time slider

- Dual-thumb range slider fixed at the bottom of the page, spanning the full TAF validity window.
- Labels update live as thumbs are dragged.
- On every drag, `updateMapForWindow()` recomputes worst/best colour and convective visibility for every airport using its TAF `validPeriod` bounds, and applies changes immediately via Leaflet `setStyle` / `setOpacity`.
- Slider position persists across auto-refresh via `localStorage` (stored as absolute UTC millisecond timestamps, clamped to the new TAF window on restore).

### Status notice and auto-refresh

- Centered transparent status notice:
	- `Airport Color Code` (first line)
	- `Prototype - not intended for operational use` (second line, in red)
	- `Codebase changed: <timestamp>` (from latest commit on `main`)
	- `Last Issue Time: <timestamp> (<ICAO>)`
- Client-side auto-refresh:
	- countdown timer (H:MM:SS) in lower-right corner
	- page reloads at 02:30, 05:30, 08:30, 11:30, 14:30, 17:30, 20:30, 23:30 UTC — aligned with the GitHub Actions schedule
	- map center/zoom persisted in `localStorage` across refreshes

## Repository Layout

- `airportcolorcode.py`: Compatibility entrypoint used by local runs and GitHub Actions.
- `app.py`: Top-level orchestration for fetch, enrich, render, and post-processing.
- `config.py`: Shared constants, API URLs, colour state hex values, `UNAVAILABLE_COLOR`, and local output/icon paths.
- `taf_client.py`: TAF list retrieval and concurrent per-airport IWXXM enrichment (fetched in parallel via `ThreadPoolExecutor`). Serialises `ForecastPeriod` data as `parsedForecastPeriods`, and the TAF `validPeriod` bounds as `parsedTafBegin` / `parsedTafEnd`, onto each feature's properties dict.
- `iwxxm_parser.py`: IWXXM XML parsing and unit conversion. Key exports:
  - `ForecastPeriod` — one record per forecast period; carries time bounds, change type, colour state, rank, ceiling, visibility, CAVOK, and convective flags.
  - `ParsedConditions` — top-level result; holds the `forecast_periods` list, aggregated flags, and the TAF `validPeriod` bounds (`taf_begin` / `taf_end` as ISO 8601 UTC strings).
  - `_apply_becmg_base_splits` — splits the BASE period at weather-changing BECMG boundaries; skips wind-only BECMGs. Always active.
- `logic.py`: Centralised business logic:
  - `COLOUR_STATE_RANK` / `_COLOUR_STATE_THRESHOLDS` — rank dict and threshold table.
  - `colour_state_hex(state_code)` — hex colour lookup.
  - Convective detection helpers and priority resolution.
  - Forecast availability display logic.
- `map_renderer.py`: Folium map rendering. Builds concentric circle markers (initial colours from current-time state), always renders the best ring, renders all three convective marker types for airports with any convective in their TAF (all initially hidden). After the loop, injects `window.LAYER_MAP`, `window.COLOUR_STATE_HEX`, and `window.UNAVAILABLE_HEX` as a `<script>` element for use by the slider JS.
- `html_postprocess.py`: Post-processing pipeline:
  - Status notice and auto-refresh injection.
  - Injects `<link rel="stylesheet" href="mobile.css">` for mobile responsive styles.
  - Time slider HTML/CSS/JS block; embeds `AIRPORT_PERIODS` and `AIRPORT_TAF_WINDOWS` JSON. The `updateMapForWindow()` function uses the TAF `validPeriod` bounds per airport to decide whether to show colours or gray.
- `airport_color_codes.html`: Generated map output.
- `mobile.css`: Responsive stylesheet; uses `@media (max-width: 600px)` rules to adapt the status notice, legend, countdown timer, and TAF slider for small screens. Desktop layout is unchanged.
- `ts_symbol.png`: Local icon asset.
- `snapshot.py`: Headless-browser PNG export utility. See [Snapshot Export](#snapshot-export) below.
- `.github/workflows/publish-map.yml`: GitHub Actions workflow (pip dependency caching enabled).

## Quick Start

### 1. Create and activate virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 1b. Create and activate a local mamba environment (Python 3.13)

```bash
mamba create -n airportcolorcode313 python=3.13 -c conda-forge -y
mamba activate airportcolorcode313
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate map

```bash
python airportcolorcode.py
```

Generated output: `airport_color_codes.html`

## GitHub Pages Deployment

Workflow file: `.github/workflows/publish-map.yml`

- Triggers: push to `main`, `workflow_dispatch`, scheduled at `25 2,5,8,11,14,17,20,23 * * *` (8 times/day, ~5 minutes before each auto-refresh)
- Build: installs Python 3.13 + cached pip dependencies, runs `airportcolorcode.py`, copies output to `index.html`, uploads Pages artifact
- Deploy: publishes artifact to GitHub Pages

Enable Pages:

1. Push repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Source: GitHub Actions**.

## Snapshot Export

`snapshot.py` renders a PNG of the live published map by driving a headless Chromium browser via [Playwright](https://playwright.dev/python/).

### Additional setup

```bash
pip install playwright flask   # flask only needed for server mode
playwright install chromium
```

### One-shot CLI

```bash
python snapshot.py \
  --bbox "min_lon,min_lat,max_lon,max_lat" \
  --buffer 0.5 \
  --start "2026-06-08T12:00Z" \
  --end   "2026-06-08T18:00Z" \
  --output snapshot.png \
  --width 1280 --height 900
```

| Argument | Required | Default | Description |
|---|---|---|---|
| `--bbox` | yes | — | Bounding box as `min_lon,min_lat,max_lon,max_lat` (WGS-84 decimal degrees) |
| `--buffer` | no | `0.5` | Extra padding on every side of the bbox, in degrees |
| `--start` | no | — | UTC ISO-8601 datetime for the time-slider start handle |
| `--end` | no | — | UTC ISO-8601 datetime for the time-slider end handle |
| `--output` | no | `snapshot.png` | Output file path |
| `--width` | no | `1280` | Viewport width in pixels |
| `--height` | no | `900` | Viewport height in pixels |

Omitting `--start` / `--end` leaves the slider at the page's default position.

### HTTP server mode

```bash
python snapshot.py --serve                          # 127.0.0.1:8000
python snapshot.py --serve --host 0.0.0.0 --port 5000
```

Then call the endpoint from any HTTP client:

```
GET http://localhost:8000/snapshot?bbox=4.0,55.0,32.0,72.0&buffer=0.5&start=2026-06-08T12:00Z&end=2026-06-08T18:00Z
```

The response is a raw PNG (`Content-Type: image/png`). All query parameters match the CLI arguments above; only `bbox` is required.

### Python API

```python
from snapshot import take_snapshot

take_snapshot(
    bbox=(4.0, 55.0, 32.0, 72.0),
    buffer_deg=0.5,
    slider_start="2026-06-08T12:00Z",
    slider_end="2026-06-08T18:00Z",
    output="norway_area.png",
)
```

## Operational Notes

- Individual airport IWXXM requests are fetched concurrently (up to 20 workers); per-airport failures do not stop the run.
- If the GitHub API is unreachable or rate-limited, `Codebase changed` displays as `unavailable`.
- Output path is fixed relative to script location for local and CI consistency.
- All UI state (slider position, checkbox toggles, map view) persists across auto-refresh via `localStorage`.

