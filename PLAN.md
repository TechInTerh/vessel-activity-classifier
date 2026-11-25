# PLAN — AIS trajectory labeler (single HTML page)

Goal: one self-contained `ais_trajectory_labeler.html` (repo root, next to
`sample_data.parquet`) to load AIS data, plot vessel trajectories on
OpenStreetMap, and let the user label segments of trajectories.

## Sample data findings (`sample_data.parquet`)

- 9,275 rows x 19 cols, 5 vessels, `2025-01-01 00:00` -> `04:17`.
- Vessel id: `transponder_id` (string). Time: `timestamp_recv` (datetime64).
- `longitude` / `latitude` float64, no nulls. `geometry` = WKB Point bytes (BLOB).
- Numeric nav status: `status` (all 0.0 in this sample; AIS codes 0-15).
- Other props shown on point click: `sog`, `cog`, `heading`, `shiptypeais`,
  `ship_type_str`, `length`, `beam`, `draught`, `message_id`, `messagetype`, ...

## Stack (no build step, needs internet on open)

| Concern | Choice |
|---|---|
| Map | Leaflet 1.9.4 (jsDelivr) + OSM standard tiles, `preferCanvas: true` |
| Data read/write | DuckDB-WASM `@duckdb/duckdb-wasm@1.29.0` via `cdn.jsdelivr.net/npm/.../+esm`; `getJsDelivrBundles()` + `selectBundle()` + Blob-URL worker (documented pattern, verified via context7) |
| Parquet save | `COPY (SELECT ...) TO 'out.parquet' (FORMAT PARQUET)` then `db.copyFileToBuffer('out.parquet')` (API verified via context7) |

## Data flow

1. **Load**: file input (`.parquet` / `.csv` / `.geojson` / `.json`) ->
   `db.registerFileHandle(name, file, DuckDBDataProtocol.BROWSER_FILEREADER, true)`.
   Source SQL per format: `read_parquet(...)`, `read_csv_auto(...)`,
   `read_json_auto(...)` (GeoJSON: extract `geometry.coordinates`, explode
   LineString coords; Point features used directly).
2. **Column auto-detect** (override dropdowns shown if any is missing):
   vessel <- `mmsi|transponder_id|vessel_id|id`; time <-
   `timestamp_recv|timestamp|time|datetime|date`; lon/lat <-
   `longitude|lon|lng|x` / `latitude|lat|y`; status <-
   `status|navigation_status|navigational_status|nav_status`; geometry <-
   `geometry` (WKB hex via `hex(geometry)` decoded in JS, or GeoJSON string).
   Geometry is used when present; otherwise computed from lon/lat (WGS84).
3. **Normalize**: one SQL pass selecting `row_number() OVER () AS __row_id, *`
   plus extracted lon/lat -> JSON rows kept in memory. Group by vessel, sort by
   time. Points: `{__row_id, vessel, timeMs, lon, lat, status, props}`.

## Map & interaction

- One `L.LayerGroup` per vessel: polyline + `circleMarker`s colored by numeric
  AIS status (fixed 0-15 palette + legend). **Max 50 vessels plotted**; sidebar
  vessel list with checkboxes enforces the cap.
- Focus mode: vessel dropdown + prev/next buttons; only the focused trajectory
  stays on the map, others hidden. "Show all" restores.
- Click a point -> sidebar shows all its properties. Click two points on the
  same trajectory -> all points between are auto-selected (highlighted).
- Dedicated **Selection** panel: vessel, #points, dTime and haversine distance
  between endpoints, cumulative along-track distance of the segment.
- Label buttons **Under way / Fishing / At anchor / Outlier** (+ clear) apply
  `status_label` to the selection (or single clicked point). Labeled points get
  a colored ring (label color) on top of the status fill.
- **Remove as outlier**: tags selection `Outlier` and removes those points from
  the map plotting (kept in memory/data so they are still saved); an **Undo
  removal** button reverts the last removal batch (points + previous labels).
- Esc / "Clear selection" resets the two-click selection.

## State model

`state = { rawRows, columns, map: {vessel,time,lon,lat,status,geom}, pointsByVessel: Map, labels: Map<__row_id,label>, removed: Set<__row_id>, selection: {vessel, i0, i1} | {vessel, point} , focus: vesselId|null, visible: Set<vesselId> }`

## Save

- Labels registered as JSON (`db.registerFileText`), then:
  `COPY (SELECT t.*, l.status_label FROM (SELECT row_number() OVER () AS __row_id, * FROM <sourceSql>) t LEFT JOIN read_json('labels.json') l USING (__row_id)) TO 'out.parquet' (FORMAT PARQUET)`
  — all original columns (incl. WKB `geometry` BLOB) preserved, `status_label`
  appended. Output name: `<original_basename>_labeled.parquet`.
- Browser limitation: a page cannot silently write next to itself. Strategy:
  first Save uses `showDirectoryPicker()` once, the handle is persisted in
  IndexedDB, and the parquet is written directly into that folder; a
  "Save as..." button uses `showSaveFilePicker`; fallback = Blob download.

## Verification

- `node --check` on the extracted JS (node v22 available).
- Unit-test pure logic (WKB decode, haversine, range selection, column detect)
  in the TS sandbox against real values from `sample_data.parquet`.
- Manual checklist for the browser run (load sample, plot, select, label,
  remove, save).

## Assumptions

- CDN libraries at runtime are acceptable; label set fixed to the 4 categories;
  save always to parquet even for csv/geojson input.
