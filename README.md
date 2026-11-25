# Vessel Activity Classifier — AIS trajectory labeler

A single self-contained HTML page (`ais_trajectory_labeler.html`) to load AIS
(Automatic Identification System) points, plot vessel trajectories on an
OpenStreetMap background, and label segments of each trajectory by hand.

See `PLAN.md` for the design. `sample_data.parquet` is an example input.

## Run it

The page needs internet access on first open (CDN libraries + map tiles), and
**must be served over HTTP, not opened as `file://`**: OpenStreetMap's tile
usage policy requires an identifiable `Referer` header, which browsers do not
send for `file://` pages (that is what causes the 403 "Access blocked").

From this directory, start any static server, e.g.:

```bash
python3 -m http.server 8000        # or: npx http-server -p 8000
# or: php -S localhost:8000
# or in VS Code: "Live Server" extension -> Open with Live Server
```

Then open <http://localhost:8000/ais_trajectory_labeler.html>.

If OSM tiles are still blocked (e.g. the browser strips Referers), the app
auto-switches to a CARTO basemap (OpenStreetMap data); other basemaps are in
the layer switcher at the top-right of the map.

## Input data

Load a `.parquet`, `.csv`, `.geojson`/`.json` file with the "Load file" button.

Column mapping is auto-detected (override in the "Column mapping" panel):

| Role | Accepted column names |
|---|---|
| vessel id | `mmsi`, `transponder_id`, `vessel_id`, `ship_id`, `id` |
| time | `timestamp_recv`, `timestamp`, `time`, `datetime`, `date` |
| longitude / latitude | `longitude`/`lon`/`lng`/`x`, `latitude`/`lat`/`y` |
| navigation status (color) | `status`, `navigation_status`, `navigational_status`, `nav_status` (numeric AIS code 0–15) |
| geometry | `geometry`, `geom`, `wkb_geometry`, `the_geom`, `shape` (WKB / GeoJSON / WKT); if absent, lon/lat are used (WGS84) |

Points are grouped by vessel id and sorted by time.

## Usage

- Up to **50 trajectories** are plotted at once; toggle vessels in the sidebar
  list. Click a vessel name (or use **Prev/Next**, or the vessel dropdown) to
  focus one trajectory and hide the others; **Show all** restores.
- Points are colored by numeric navigation status (legend in the sidebar).
- **Click a point** to see all its properties (sog, cog, ship_type, status, …)
  in the Point panel.
- **Click two points on the same trajectory** to select the whole segment
  between them. The Selection panel shows the time and distance between the
  endpoints plus the along-track distance. `Esc` or "Clear selection" resets.
- **Label the selection** with the buttons: Under way / Fishing / At anchor /
  Outlier (labeled points get a colored ring). "Clear label" removes it.
- **Remove as Outlier** tags the selection as `Outlier` and removes those
  points from the map (they are still kept in the saved data). **Undo removal**
  reverts the last removal (restores points and their previous labels).
- **Save parquet** writes `<input_name>_labeled.parquet` with all original
  columns plus a new `status_label` column. Browsers cannot write silently
  next to the page, so: the first save lets you pick a folder once ("Choose
  folder" / save picker), the folder handle is remembered (IndexedDB) and
  later saves write directly into it; otherwise a download is offered.

## Output

Parquet file identical to the input (all original columns, incl. geometry)
plus `status_label` (one of the label categories, `NULL` if unlabeled).
